# Brownian Noise Generator: Technical Specification

Draft 0.2 · 12 November 2026 · Status: Ready to build

## 1. Overview

A React Native app for iOS and Android that plays continuous brown noise. The UI is a title and one play/pause button. All audio work is done in C++ (miniaudio for output, KISS FFT for synthesis) and is reached from JavaScript through a C++ TurboModule. A thin platform layer (Kotlin on Android, Swift/Objective-C++ on iOS) receives OS audio events and reads bundled files.

**Goals:** continuous, click-free noise; graceful pause on button press, phone call, or interruption; immediate stop on headphone unplug; correct release of all audio resources on exit.

**Non-goals for v1:** EQ, volume control (system volume is used), sleep timer, presets.

## 2. Terms and constants

| Name | Value | Meaning |
| --- | --- | --- |
| N | 4096 | Epoch length in samples |
| H | N/2 = 2048 | Hop size |
| fs | device native rate | Bin k is at k·fs/N Hz (about 11.7 Hz per bin at 48 kHz) |
| C | 16384 | Ring buffer capacity in samples (power of two) |
| LOW / HIGH | 3072 / 5120 | Wake and refill watermarks in samples (tunable) |

**Epoch:** one windowed N-sample block. **Committed:** samples in the ring buffer that are final and readable by the audio callback. **Pending tail:** the last H samples of the newest epoch, written to the ring but not yet final, because the next epoch's first half must still be added to them.

## 3. Architecture

Layers, top to bottom:

1. **JS/TS UI:** title and button; calls `togglePlayPause()`.
2. **C++ TurboModule (`BrownNoiseModule`):** thin; forwards calls to the engine.
3. **C++ `NoiseEngine` (process singleton):** owns the miniaudio device, DSP thread, control worker, ring buffer, and flags. Platform-agnostic.
4. **Platform layer (Kotlin on Android, Swift and Objective-C++ on iOS):** reads the tables asset, listens to OS audio events, manages audio focus or audio session, runs the finished-flag poller, and calls the engine through JNI or Objective-C++.

| Thread | Owner | Rules |
| --- | --- | --- |
| JS / UI | React Native | Never blocks on audio. `togglePlayPause()` returns immediately. |
| Control worker | Engine | One thread that runs queued commands (start, soft pause, hard stop, stop device, shutdown) serially. May block in `ma_device_start` and `ma_device_stop`. |
| DSP | Engine | Created once, parked on a semaphore. Synthesizes epochs. Not real-time, but one epoch must finish well inside one hop (about 43 ms at 48 kHz). |
| Audio callback | miniaudio | Real-time. No allocation, locks, logging, JNI, or blocking calls. Its only wake-up of another thread is a semaphore post to the DSP thread. |
| Platform events and poller | OS / platform layer | Set flags or enqueue commands only. |

## 4. Data file

The spectrum and window ship in one binary file, `brown_noise_tables.bin`, instead of XML. XML would add a parser dependency to parse about 6,000 floats that never change. The file is generated at build time and bundled as an app asset (Android `assets/`, iOS bundle resource). All values are little-endian.

| Offset | Type | Content |
| --- | --- | --- |
| 0 | char\[4\] | Magic `NZTB` |
| 4 | u16 | Version = 1 |
| 6 | u16 | Reserved = 0 |
| 8 | u32 | N = 4096 |
| 12 | u32 | spectrum\_len = 2049 |
| 16 | u32 | window\_len = 4096 |
| 20 | f32\[2049\] | Base magnitudes S\[0..2048\] |
| 8216 | f32\[4096\] | Window w\[0..4095\] |
| 24600 | u32 | CRC-32 of all preceding bytes (total size 24,604 bytes) |

**Loading:** the platform layer reads the file (C++ cannot open Android assets directly) and passes the bytes to `engine.init()`. The engine validates the magic, version, sizes, CRC, that all values are finite, that S is non-negative with S<sub>0</sub> = 0, and that the window lies in [0, 1]. On failure the engine stays uninitialized, the button does nothing, and a short error line is shown under the title.

**Contents** (produced by `tools/gen_tables.py`, never computed at runtime):

- S<sub>0</sub> = 0 (no DC).
- S<sub>k</sub> = G / sqrt(k² + kc²) for k ≥ 1, with kc = 2 bins. This is magnitude proportional to 1/k (−6 dB per octave, PSD proportional to 1/f²) with a first-order low-frequency roll-off at about 23 Hz at 48 kHz. Brown noise carries huge energy in the lowest bins that phone speakers cannot reproduce, so the roll-off saves headroom.
- G is calibrated by Monte Carlo simulation of the exact runtime algorithm so that final output RMS is about 0.1 (−20 dBFS). It also absorbs KISS FFT's unnormalized inverse scaling and the window's power.
- w is the sine window, w<sub>n</sub> = cos((πn/N) - (π/2)). 

The tables are defined in bin units, so the same file serves any device sample rate.

## 5. DSP specification

### 5.1 Per-epoch synthesis (DSP thread)

Preallocated at init: spectrum buffer X (2049 complex values), time buffer x (4096 floats), and the KISS FFT real-inverse config from `kiss_fftr_alloc(4096, 1, NULL, NULL)`.

1. For k = 1..2047: draw u from U<sub>[0.5, 1.5)</sub> independently per bin and per epoch. Set X<sub>k</sub> = S<sub>k</sub>·u.
2. Set X<sub>0</sub> = 0. Set X<sub>2048</sub> = ±S<sub>2048</sub>·u with imaginary part 0 and a random sign (the Nyquist bin must be real).
3. Run `kiss_fftri(cfg, X, x)`. The real inverse transform supplies the negative frequencies implicitly and produces N real samples, unnormalized (scaling is folded into S).
4. Multiply: x<sub>n</sub> = x<sub>n</sub>·w<sub>n</sub>.
5. Commit to the ring buffer (6.2), clamping samples to [−1, 1] as a safety net that should never trigger at the target level.

### 5.2 Random numbers

PCG32 or xoshiro128++, one instance owned by the DSP thread, seeded once from `std::random_device` at init (not reseeded on resume). Uniform floats come from the top 24 bits of the generator output.

### 5.3 Overlap-add and window choice

Epochs overlap by 50%. Because consecutive epochs are statistically independent, output power across a seam is proportional to w²<sub>n</sub> + w²<sub>n+H</sub>. With a sine window this sum is exactly constant. The window is data loaded from the file, so switching needs no code change.

### 5.4 Compute budget

One 4096-point real IFFT and 4096 + 2049 multiplies per epoch. Expected well under 1 ms on any recent phone. Acceptance: p99 under 5 ms (measured).

## 6. Ring buffer and callback

### 6.1 Structure

A mono float ring buffer of capacity C, addressed by monotonically increasing u64 counters taken modulo C.

- `read_total`: written only by the callback.
- `commit_end`: written only by the DSP thread, with release stores.
- Readable samples = `commit_end − read_total`.
- The pending tail occupies `ring[commit_end, commit_end + H)`. It is owned by the DSP thread and invisible to the callback.

### 6.2 Commit procedure (DSP thread)

Precondition: free space C − readable is at least 2H.

```
if first_epoch:
    ring[commit_end .. +H) = x[0..H)        // fade-in half, written as-is
else:
    ring[commit_end .. +H) += x[0..H)       // overlap-add onto pending tail
commit_end += H                             // release store: these H samples are final
ring[commit_end .. +H) = x[H..N)            // new pending tail, written as-is
first_epoch = false
```

### 6.3 DSP loop

```
dsp_thread():
  loop:
    wait(dsp_sem); wake_pending = false
    if shutdown_requested: return
    repeat:
      if pause_requested:
          if not final_committed:
              if not first_epoch: commit_end += H   // tail becomes final: the fade-out
              final_committed = true                // release store, after commit_end
          break
      if readable >= HIGH or free < 2H: break
      synthesize epoch x; commit(x)                 // 5.1, 6.2
```

### 6.4 Audio callback

```
audio_callback(out, frames):        // interleaved f32, 2 channels
  if hard_mute: zero(out); return
  fin = final_committed.load(acquire)   // must be read BEFORE commit_end
  end = commit_end.load(acquire)
  rd  = read_total
  n   = min(end - rd, frames)
  for i < n: out[2i] = out[2i+1] = ring[(rd + i) mod C]
  zero the remaining frames
  read_total.store(rd + n, release)
  if not fin and n < frames: underrun_count++          // debug counter
  if fin and rd + n == end:
      audio_finished.store(true, release)               // fully drained; zeros from now on
  else if not pause_requested and (end - (rd + n)) < LOW:
      if not wake_pending.exchange(true): post(dsp_sem) // coalesced wake
```

Reading `final_committed` before `commit_end` guarantees that if the flag is true, the `commit_end` value seen is the final one. Anything that requests a pause sets `pause_requested` before posting to the semaphore, so the DSP thread cannot miss it.

## 7. Control and state

### 7.1 Flags

| Flag | Written by | Read by | Meaning |
| --- | --- | --- | --- |
| `pause_requested` | Control path | DSP, callback | Soft pause requested. Stops refilling. |
| `final_committed` | DSP | Callback | Final tail committed. No more epochs will arrive. |
| `audio_finished` | Callback | Platform poller | Everything has been fed to miniaudio. Zeros from here on. |
| `hard_mute` | Control path | Callback | Callback writes zeros immediately (unplug path and shutdown). |
| `shutdown_requested` | Control path | DSP, worker | Exit threads. |
| `wake_pending` | Callback, control path, DSP | Same | Coalesces DSP wake-ups. |

All are `std::atomic` with the orderings shown above. Control commands are serialized by the control worker, so the callback and DSP thread never take a lock.

### 7.2 Derived state and toggle behavior

- **Stopped:** device not started.
- **Starting:** control worker is running the start sequence.
- **Playing:** device started, `pause_requested` clear.
- **Pausing:** device started, `pause_requested` set (draining).

`togglePlayPause()` acts natively, so JS never tracks state: Stopped starts playback, Playing requests a soft pause, and presses during Starting or Pausing are ignored (a short window, roughly 200 ms).

### 7.3 Start and resume

1. Platform layer requests audio focus (Android) or activates the audio session (iOS). If denied, abort.
2. Check the device is initialized and stopped, and the DSP thread is parked.
3. Reset: clear `pause_requested`, `final_committed`, `audio_finished`, `hard_mute`; set `read_total = commit_end = 0`; set `first_epoch = true`. This is safe because neither the callback nor the DSP thread is running.
4. Wake the DSP thread and wait until readable is at least HIGH (poll every 1 ms, 500 ms timeout). That is about three epochs. At each checkpoint, abort if `hard_mute` has been set.
5. `ma_device_start`. If it fails (for example the route changed while stopped), uninit and re-init the device once and retry. On a second failure, report the error.
6. Playback begins with the first epoch's rising window half, a fade-in of about 43 ms.

### 7.4 Soft pause (button, call, interruption, other events)

1. `requestSoftPause()` sets `pause_requested`, then posts one wake to the DSP thread so it can finalize.
2. The DSP thread commits the pending tail (the falling window half, a fade-out) and sets `final_committed`. It then parks.
3. The callback stops waking the DSP thread, plays out everything remaining including the tail, sets `audio_finished`, and then writes zeros.
4. While in Pausing, the platform poller checks `audio_finished` every 50 ms. When it is set, the poller calls `engine.stopDevice()`, which makes the control worker call `ma_device_stop`. State becomes Stopped.

Worst-case time from event to silence is about (HIGH − 1 + H) + H = 9,215 samples, roughly 192 ms at 48 kHz. Poll delay does not add audible latency because zeros are already playing. Acceptance target: 250 ms or less.

### 7.5 Hard stop (headphone unplug)

1. The platform layer calls `engine.hardStop()`, which synchronously sets `hard_mute` on the calling thread. The callback outputs zeros from its next invocation.
2. The command is placed at the front of the control queue, and the worker calls `ma_device_stop` immediately.
3. Then `pause_requested` is raised and the DSP thread is woken so it parks.
4. State becomes Stopped. Resume goes through 7.3 and starts from a fresh signal.

Audio already queued in miniaudio, the OS, or the hardware cannot be recalled. Residual time to silence is determined on real devices (see 14).

## 8. Platform events

| Event | Android source | iOS source | Action |
| --- | --- | --- | --- |
| Play/pause button | TurboModule | TurboModule | Toggle |
| Incoming call, audio focus loss (permanent, transient, duck) | `AudioManager` focus listener | `AVAudioSession.interruptionNotification` (began) | Soft pause, no auto-resume |
| Headphones unplugged, Bluetooth disconnected | `ACTION_AUDIO_BECOMING_NOISY` | Route change, reason `oldDeviceUnavailable` | Hard stop |
| Headset, notification, or lock-screen pause | `MediaSession` callback | `MPRemoteCommandCenter` pause command | Soft pause |
| Headset, notification, or lock-screen play | `MediaSession` callback | `MPRemoteCommandCenter` play command | Start |
| Device stopped or error reported by miniaudio | miniaudio notification callback | Same | Mark Stopped, clear flags, release focus or session |
| App moved to background | Lifecycle | Scene phase | No action (keep playing) |
| App closing, module invalidated | Service `onDestroy` or `onTaskRemoved`, module `invalidate()` | `applicationWillTerminate` (best effort), module `invalidate()` | Shutdown (9.3) |

After any stop, the platform layer abandons audio focus (Android) or deactivates the session with `notifyOthersOnDeactivation` (iOS) so other apps can resume.

## 9. Lifecycle sequences

### 9.1 Initialization

1. Platform layer reads `brown_noise_tables.bin`, sets up the audio infrastructure (media session, foreground service, audio session category), and does not activate audio yet.
2. `engine.init()` validates the tables, allocates the ring buffer, scratch buffers, and KISS config, and creates the parked DSP thread and the control worker.
3. The engine configures and initializes the miniaudio device (section 10) without starting it, and registers the notification callback.
4. State is Stopped. The button is live.

### 9.2 Play and pause

See 7.3, 7.4, and 7.5. The device stays initialized between plays. Only `ma_device_start` and `ma_device_stop` are used on pause and resume.

### 9.3 Shutdown (idempotent)

1. Set `shutdown_requested` and `hard_mute`.
2. If the device is started, call `ma_device_stop`. Never wait for a soft drain.
3. Wake the DSP thread and the control worker, then join both.
4. `ma_device_uninit`.
5. Free the KISS config, tables, and ring buffer.
6. Platform layer: abandon audio focus, deactivate the audio session, release the media session, stop the foreground service, unregister receivers.

After shutdown, all engine calls are no-ops. Shutdown must never be called from the audio callback. On iOS a kill by the OS gives no guaranteed hook, but the OS reclaims the audio device when the process ends.

## 10. miniaudio configuration

| Field | Value | Reason |
| --- | --- | --- |
| `deviceType` | `ma_device_type_playback` | Output only |
| `playback.format`, `channels` | `ma_format_f32`, 2 | Float output; mono signal duplicated to both channels |
| `sampleRate` | 0 | Device native rate, avoids resampling |
| `performanceProfile` | `ma_performance_profile_conservative` | Latency is not a goal; saves battery and reduces underruns |
| `periodSizeInMilliseconds`, `periods` | 20, 3 | Starting point; the device may override. Tune on hardware. |
| `noFixedSizedCallback` | false (default) | Consistent callback sizes simplify the ring copy |
| `noClip`, `noDisableDenormals` | defaults | The engine clamps its own output |
| `dataCallback`, `pUserData` | Engine callback, engine pointer | See 6.4 |
| `aaudio.usage`, `aaudio.contentType` | media, music | Android routing and focus behavior |
| notification callback | Engine handler | Started, stopped, rerouted, interruption events (verify names for the pinned version) |

On iOS the platform layer owns `AVAudioSession` (category playback, activate on start, deactivate after stop). Configure miniaudio's own session handling so the two do not conflict (context-level CoreAudio options; verify names for the pinned version).

## 11. UI and TurboModule API

**Screen:** the text `Brownian Noise` (exactly as requested; see open question 1) and a play/pause button.

**Button:** one static vector icon showing the combined play/pause symbol. It never changes with state. Use a vector asset rather than a Unicode glyph, since glyph rendering varies by OS. Touch target at least 48 dp / 44 pt. Platform press feedback (ripple or opacity) is allowed because it does not reflect play state. `accessibilityRole=button`, label Play or pause.

**TurboModule spec (`NativeBrownNoise.ts`):**

```ts
export interface Spec extends TurboModule {
  togglePlayPause(): void;   // non-blocking; native decides the action
}
```

No state events are needed in v1 because the button does not reflect state. Implemented as a C++ TurboModule registered through the app's C++ module provider. Requires the New Architecture, so it does not run in Expo Go (development build or bare workflow).

**Engine C++ surface (used by the TurboModule and platform shims):** `init(bytes, len)`, `togglePlayPause()`, `requestSoftPause()`, `hardStop()`, `isAudioFinished()`, `stopDevice()`, `shutdown()`.

## 12. Background playback and permissions

Brown noise is typically used with the screen off, so background playback is in scope.

- **Android:** foreground service of type `mediaPlayback` with a media notification and `MediaSession`; manifest permissions `FOREGROUND_SERVICE` and `FOREGROUND_SERVICE_MEDIA_PLAYBACK`; `POST_NOTIFICATIONS` runtime permission on Android 13 and later. Verify whether a wake lock is needed on target devices.
- **iOS:** `UIBackgroundModes` includes `audio`; `AVAudioSession` category playback; `MPNowPlayingInfoCenter` and `MPRemoteCommandCenter` for lock-screen controls.

## 13. Dependencies and tooling

- **miniaudio** (single header, pinned version). Backends: AAudio with OpenSL ES fallback on Android, Core Audio on iOS. Define `MA_NO_DECODING`, `MA_NO_ENCODING`, `MA_NO_GENERATION`, `MA_NO_RESOURCE_MANAGER`, `MA_NO_NODE_GRAPH`, and `MA_NO_ENGINE` to cut size.
- **KISS FFT** (pinned version, BSD-3-Clause; include attribution), float scalar type, using `kiss_fftr` and `kiss_fftri`.
- **React Native** with the New Architecture (0.76 or later); C++17; Android NDK with CMake (arm64-v8a, plus x86\_64 for emulators). AAudio needs Android API 26+; verify minSdk against the chosen React Native version.
- **tools/gen\_tables.py** (numpy): writes the tables file, runs the Monte Carlo gain calibration, and reports PSD slope and seam power dip.
- **tools/ref\_synth.py:** a numpy reference of the full synthesis path for listening tests and for checking the C++ output.

## 14. Testing and acceptance

**Host unit tests (C++, no device):**

- Table loader rejects bad magic, version, size, CRC, NaN, and out-of-range values.
- Seeded synthesis is deterministic.
- PSD of generated audio has slope within ±1 dB of −6.02 dB per octave between 100 Hz and 10 kHz (Welch average).
- No discontinuities at seams (max sample-to-sample step within the expected statistical range); report seam power.
- Ring buffer wrap-around, and a producer/consumer stress test under ThreadSanitizer.
- Pause protocol: `audio_finished` rises exactly when the last committed sample is consumed; the tail is the fade-out; pause during prefill produces no garbage.

**Device tests (iOS and Android):**

- Soft pause: button-to-silence 250 ms or less.
- Hard stop: unplug wired and Bluetooth headphones while playing; record time to silence and set a target from the measurements. Compare against `periodSizeInMilliseconds` and `periods` settings.
- Incoming call and audio focus loss pause playback; no auto-resume.
- 1,000 rapid play/pause cycles: no thread, memory, or handle growth; no stuck state.
- One-hour and eight-hour screen-off soak: underrun counter stays at zero or is explained.
- Kill the app, swipe it away, and reload JS: audio stops and resources are released.
- Resume after hard stop, after soft pause, and after a route change while stopped.

## 15. Decisions made to fill gaps

These go beyond or adjust the original request. Each is easy to reverse.

1. **Random phase added (5.1).** The request describes magnitude jitter only. Without random phase the output would be a repeating waveform or an impulse.
3. **DSP thread created once and parked,** not created per press. "Start" means waking it. Thread creation never happens in the callback.
4. **Platform layer is Kotlin on Android and Swift/Objective-C++ on iOS.** Kotlin alone does not cover iOS.
5. **Control worker thread** so the JS thread never blocks on `ma_device_start` or `ma_device_stop`, and commands are serialized without locks on real-time paths.
6. **DSP thread commits the tail on pause,** with one final wake. This avoids a race between the callback and an epoch that is mid-synthesis when the pause flag is raised.
7. **`hard_mute` flag added to the unplug path** so the callback goes silent at its next invocation instead of continuing until the device stop completes.
8. **Mono signal duplicated to stereo.**
9. **Binary tables file** replaces XML, with a CRC and validation.
10. **Prefill before device start,** and one re-init and retry if `ma_device_start` fails.
11. **Presses during Starting and Pausing are ignored,** and interruptions never auto-resume.

## 16. Open questions

3. **Poller versus engine-side stop.** An alternative to the platform poller: after the callback sets `audio_finished` it also wakes the DSP thread, and the DSP thread (a non-audio thread) calls `ma_device_stop` itself. That removes the 50 ms poll and the duplicated iOS and Android poller code. Which is preferred?
4. **Accessibility.** A static icon gives screen readers no state. Option: expose a state-dependent accessibility label with no visual change, which needs a native-to-JS state event.
5. **Stereo.** Two independent decorrelated channels would sound wider and double DSP cost (still negligible). Mono duplicated is the v1 default.
6. **Press during Pausing.** Ignore (current) or latch a resume that fires once the device stops?
7. **Latency versus safety.** LOW and HIGH set the soft-pause latency (about 192 ms worst case). Lower values reduce latency but risk underruns on slow devices.
8. **Device stays open while paused.** Simple and fast to resume, but holds the audio stream. Consider closing it after a timeout if testing shows battery or routing problems.
