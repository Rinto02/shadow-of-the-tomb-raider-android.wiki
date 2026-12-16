# Recommended Settings and Performance

All settings below are in **Graphics**. Resolution labels show actual render pixels for your panel, not fictional “p” names.

## Measured evidence

Before v1.2.0, CI #127 was tested on a Redmi Turbo 4 Pro / Adreno 825 with an imported Turnip driver at **1560×720, Balanced, TAA**:

- Win-FG + SGSR1 were active in the log: 4,800 real input presents → 9,595 output, fallback 0
- Screenshots showed **21→42 FPS at GPU 98%** and a heavy scene at **12→24 FPS**
- Real gameplay was roughly **12–25 FPS** at those pixels/settings
- Lara was clean, with no purple glitch, in the tested scenes

The HUD measures successful presents only. With Win-FG it shows real and output FPS measured in the same window, never simple arithmetic.

Heat is not solved and the game is GPU-bound at those settings. The exact v1.2.0 logger-off APK did not receive a fresh logged device test before release; the author played the preceding input-fix build, with no log or settings claimed.

## Untested smoother starting point

This combination is a reasoned recommendation, **not a measured result yet**:

- **Resolution:** the 1280-wide size — **1280×592** on the author's 2772×1280 panel; your label may differ by panel aspect
- **Graphics:** Balanced
- **Anti-Aliasing:** TAA
- **Shadow Quality Low:** On
- **Screen Reflections Off:** On
- **Tessellation Off:** On
- **Upscaling:** SGSR1
- **Win-FG x2:** On
- **Frame Rate:** 60 FPS

Frame generation usually needs roughly 25–30 real FPS before it feels smooth. If real FPS stays far below that, lower the render size first.

## What the switches are

Real registry Low/Balanced/High presets, Anti-Aliasing Off/SMAA/TAA, Motion Blur, Depth of Field, Resolution Scale, individual graphics overrides, and 30/60/90/120 FPS caps are wired in the launcher. SGSR1 and FSR1 are spatial upscalers with Sharpen. There is no FSR2/FSR3 label, because this DirectX 11 port does not have the motion vectors, depth, and jitter those need.

FSR1 look and cost, and the same-scene Win-FG/Upscaling OFF baseline, are still unproven.

https://github.com/Rinto02/shadow-of-the-tomb-raider-android
