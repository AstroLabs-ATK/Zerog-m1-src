# ZERO-G core: status (v0.1.0)

Portable C++17, header-only, no third-party code. Built and tested on a PC; the Vita code is built by CI only.

## What exists
| Area | File | State |
|------|------|-------|
| Photo features (light, colour, texture, orientation, repeat spacing, symmetry, entropy, grain, hash) | `features.h` | works on synthetic images; not tried on real photos |
| Picture -> 8 macro axes -> voicing (root, scale, crusher family, rhythm grid) | `world.h` | first-guess weights, untuned by ear |
| Style controls: lock, deviation, lean, range, focus, step cap | `world.h` | behaves as specified in tests |
| World generator: deterministic, variation dial, planet arrangement, anchor placement | `world.h` | works; planet type and mass use global features only |
| Kepler orbit, hover, micro-timing, tumbler lock, gears, escapement | `orbit.h` | tested against the physics |
| Aim cone, grab, cue levels, motion clutch, table-mode detector | `input.h` | logic tested; thresholds are guesses |
| Crusher, 2x/4x oversampler, lookahead summing limiter, varispeed reader, tape-stop curve | `dsp.h` | tested; see findings |

## Added 2026-11-30 (M1 groundwork)
| Area | File | State |
|------|------|-------|
| Tube anti-aliasing: ADAA1, band split, dynamic crossover | `charrack.h`, `tubeadaa.h` | tested on PC (alias drop 6 to 17 dB over plain 1x, not equal to 2x at high drive); sound **not judged by ear**; Vita cost is an ESTIMATE until M1 measures it |
| Platform-free engine: param queue, test voices, both racks, limiter, int16 + dither, load governor, cost bank | `engine.h` | 360 checks pass (also under ASan/UBSan); governor timing tested with synthetic block times only |
| Vita M1 app: boot self-test (128 then 256 frames), Tube-mode cost measurement, live audio thread, log, status screen | `vita/m1_audio/` | builds and runs on the PC stand-in; **VPK not built here (no vitasdk), never run on a Vita**; VitaSDK and vita2d names are from memory, so CI may flag one |

Known gaps: cost bank over-predicts (60.4 % vs 48.8 % measured for both racks, Tube 2x, 444 MHz), which errs on the safe side;
gesture record/replay (M2) and last-known-good preset (M5) are not started; float Tube rows in the B5 data are inconsistent and unrechecked.

## Not started
Reverb, a real tape stage (wow, flutter, saturation), pad/texture voices, mixer and layers, per-layer looper and chop,
granular engine, the Vita app (screen, touch, sensors, camera, audio out), any VitaSDK build, the MIDI plugin on hardware,
anchor tracking by walking, and local (per-region) photo features.

## Test results
- 188 checks pass, 0 fail, 35 info rows, in an optimised build.
- The same 188 pass under AddressSanitizer and UBSan.
- 11 deliberate bugs injected into the code were all caught by the tests.
- Alias level and crusher SNR were recomputed independently with numpy and agree to 4 decimals (this checks my
  measurement code, not the DSP design).
- Full log: `out/results.csv`.

## Findings that change the plan
1. **Noise feature bug (fixed).** It read 0.59 on 640x480 noise because I averaged the image before looking for grain.
   It now measures a native-resolution crop and reads 0.99 at every size.
2. **2x oversampling is not enough for hard saturation.** On a 9 kHz sine through tanh(4x): aliases sit at -11.8 dB
   with no oversampling, -37.1 dB with 2x, -81.2 dB with 4x. Use 4x for the heavy "dirty" stage.
3. **4x costs about 261 multiply-accumulates per sample per channel** (about 25 million per second for stereo at 48 kHz).
   On this PC the oversampled saturator uses about 1.4 % of one core. The Vita number is unknown.
4. **Cubic resampling is poor at high frequency.** Converting 44.1 kHz to 48 kHz with the cubic reader gives
   89 dB SNR at 1 kHz, 45 dB at 5 kHz, 24 dB at 10 kHz and 12 dB at 15 kHz. For the "play real 44.1, tape stage at the end"
   idea, the tape stage needs a better interpolator (windowed sinc or oversampled) before it is good enough for hats and air.
5. **Photo hash is fragile.** Identical pixels give the same hash; a 2 % brightness change gives a different one. Same
   file twice is safe; a re-saved or re-taken picture is a new world.
6. **Oversampler passband:** flat within 0.001 dB to 15 kHz, -0.01 dB at 18 kHz, -2.2 dB at 20 kHz. Latency 32 samples (0.67 ms at 48 kHz).
7. **Limiter:** ceiling holds on a rough signal with +18 dB spikes, transparent below the ceiling, release measured 80.02 ms
   against 80 ms set.
8. **True peak (new).** On a signal of inter-sample peaks (fs/4 sine at 45 degrees, plus bursts) the sample-peak limiter set to -1 dBFS
   leaves output true peaks at +2.06 dBTP (over by 3 dB). `Limiter::setTruePeak(true)` brings the output to -0.99998 dBTP,
   measured with a separate 16x windowed-sinc method. Costs 18 extra samples of latency (90 total, 1.9 ms at 48 kHz) and
   132 multiply-accumulates per sample per channel. `TruePeak` meter reads the fs/4 case as 1.0 (+3.01 dB over sample peak).
   Limit: 4x interpolation can under-read near Nyquist by up to -20log10(cos(pi f/4)): 0.1 dB at 9.6 kHz, 0.45 dB at 19 kHz, about 0.7 dB worst case.
   The measured error stays within that bound. Not a concern for this hi-lofi build (content above 18 kHz is not the target), so no ceiling margin is used.
9. **Cheaper oversampler from your MPC project (new).** `HalfbandOversampler4` uses the all-pass half-band structure and
   coefficients from `plugins/OlliEQ/src/tube.h` (MIT; that file does not say where the coefficients came from, so I measured them).
   tanh(4x) on a 9 kHz sine: alias -81.4 dB, the same as my FIR 4x (-81.2 dB). Linear-path gain flat to 3e-8 dB from 1 to 20 kHz.
   About 5x cheaper than the FIR on this PC (0.04 s against 0.19 s per 20 s of mono audio, minus the test sine). Phase is not
   linear and the latency is not a fixed 32 samples, so it is for saturators, not for the true-peak detector.
   Use this one for the Vita saturator; keep the FIR for the true-peak detector.

## Alignment with your MPC SDK rules (AGENTS.md, mpc-plugin-dsp skill)
- Followed: no allocation or I/O in the per-sample code; denormal-safe; tests written first and a log kept; MIT-compatible.
- Not yet followed: the core still uses `std::tanh`, `std::exp` and `std::pow` in a few control paths, and does not use
  `fastTanh` from `framework/dsp/math.h`. The Vita has no `framework/` so the core is a standalone copy. Swap to your
  `fastTanh` (the same Pade form as VISE's) before the Vita CPU benchmark.
- Not applicable to the Vita app: parameter 0 is a trim, parameter order, uid, Knob FX mapping, `plugin.json`. Those only matter if
  a piece of ZERO-G (crusher, true-peak limiter) is later turned into an MPC effect plugin.

## Chosen limiter setting (your call): true peak with 2x interpolation, ceiling -2.3 dBFS
`Limiter(48000, -2.3, 80, 1.5)` then `setTruePeak(true, 2)`. Output measured with an independent 16x interpolation, input at +4 dB over full scale.
- Steady tones, 0.05 to 0.45 fs (2.4 to 21.6 kHz), 8 phases: worst true peak -1.75 dBTP (at 21.6 kHz).
- Isolated 24-sample bursts, where the 2x detector under-reads most: worst true peak -0.75 dBTP at 21.6 kHz, -1.6 dBTP at 12 kHz,
  -1.76 dBTP at 19.2 kHz. Test P4a requires every burst result to stay at or below -0.5 dBTP.
- Theory for the worst possible phase is ceiling + up to 1.8 dB at 19 kHz and 2.4 dB at 21.6 kHz; I did not reach that in
  96 phases of tones or 64 of bursts, but I cannot rule it out for every possible signal.
- The 2x detector keeps the same 90-sample latency as 4x.

## Compared with your MPC code (same PC, -O2, 44.1 kHz, 20 s of audio; host numbers, not MPC or Vita)
| Kernel | Time per 20 s | Note |
|---|---|---|
| MPC OlliEQ `comp.h` compressor, stereo | 0.024 s | peak-hold detector, `log2Fast`/`exp2Fast` |
| MPC VISE compressor, mono | 0.071 s | |
| MPC `tube.h` 4x oversampler, mono | 0.024 s | all-pass half-bands |
| ZERO-G half-band 4x, mono | 0.022 s | same structure and coefficients as `tube.h` |
| ZERO-G FIR 4x, mono | 0.132 s | 5x dearer; linear phase |
| ZERO-G limiter, sample peak, stereo | 0.010 s (was 0.058) | O(1) sliding minimum, about 2x cheaper than `comp.h` |
| ZERO-G limiter, true peak, stereo | 0.13 s | dominated by the 4x FIR detector; cheaper on quiet passages (gate), not on loud ones |
The old limiter scanned a 73-sample window on every sample. Replacing it with a monotonic deque made it 5x faster with
identical test results (185 pass).

Possible MPC improvements, none applied (your project, your call):
- Your `framework/dsp/math.h` `fastTanh` comment says error ~1e-3. Measured: 1e-6 on [-3,3] (the comment is too pessimistic).
- VISE's comment "|err| ~1e-6 on [-4.97, 4.97]" holds only inside about +-3. Near +-4.9 the error reaches 9.4e-5, because the
  clamp to 1.0 sits where tanh is still 0.9999. Harmless for audio; the comment is the only thing wrong.
- `Eclipse` says true-peak overs are not modelled. `zerog::TruePeak` plus `Limiter::setTruePeak` would add a true-peak
  ceiling (18 samples of latency, so it would end Eclipse's "no latency"). Offer only if you want that trade.
- `comp.h` and `log2Fast`/`exp2Fast` are already accurate (log2Fast error under 5e-6 dB of the quantity, exp2Fast 1e-6 dB).
  I found no easy speed-up in them: the compressor is already about as cheap as my fixed limiter.

## Assumptions and known limits
- Tests use synthetic images. They check the maths, not how real photos or the Vita camera behave.
- Distinct-settings counts (1000 of 1000) come from my synthetic scene generator.
- All style weights and macro mappings are first guesses.
- Sensor axis conventions in `TableDetector` are parameters; the real Vita convention is unmeasured.
- Host timings are for a PC, not the Vita.

## v0.5.0 additions
* `texture.h`: Wobble, Dropout, NoiseBed, Worn, Vinyl, GrainStutter, 6-slot Rack (tests `T*`).
* `charrack.h`: Leveler, Tube, Iron, Tape, Comp, 5-slot CharRack (tests `K*`); vendored MPC `tube.h` / `comp.h` under `vendor/`.
* 308 checks pass, also under ASan/UBSan. Host benchmarks: `make bench-texture`. Not run on the Vita or the MPC; nothing listened to.
* Denormal fix (silent input was up to 12x slower in some stages). Limiter default ceiling is -2.3 dBFS.
