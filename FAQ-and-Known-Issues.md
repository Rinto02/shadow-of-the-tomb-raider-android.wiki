# FAQ and Known Issues

## Is this Lazy JIT?

No. Current releases are **on-device precompiled AOT only**. The phone precompiles your own copy before guest entry, locks the cache, and has no JIT or compile-on-miss during gameplay. v1.0.3 and earlier were historical Lazy JIT builds.

## Is this an emulator?

No Wine and no Box64. It is a native ARM64 port-in-progress with on-device AOT, a clean-room Win64 runtime, and DXVK 2.7.1 in v1.2.0.

## Why is FPS low or the phone hot?

Heat is not solved and the tested 1560×720 Balanced/TAA route was GPU-bound, with real gameplay roughly 12–25 FPS on Adreno 825. See [[Recommended Settings and Performance]] for measured evidence and the clearly labelled untested smoother starting point.

## Does Win-FG double real performance?

No. Win-FG x2 generates frames between real frames. The HUD measures real and output FPS separately from successful presents. It cannot fix low real FPS, loading stutter, or heat by itself.

## Is there FSR2 or FSR3?

No. SGSR1 and FSR1 spatial upscaling are shipped. There is no fake temporal label without motion vectors, depth, and jitter.

## Known issues / unproven

- Heat and GPU-bound performance
- DXVK 2.7.1 on Qualcomm System driver
- Same-scene Win-FG/Upscaling OFF baseline
- FSR1 look and cost
- AYN Thor confirmation for issue #2
- Other phones, pads, and game versions; the same Steam build is safest
- Long-session stability
- Exact v1.2.0 logger-off APK fresh logged device test
- A later named AOT miss is possible

Open issues include older graphics reports and the AYN Thor gamepad report. Check Issues before opening a duplicate, and include one exported log with exact settings.

https://github.com/Rinto02/shadow-of-the-tomb-raider-android
