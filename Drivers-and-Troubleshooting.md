# Drivers and Troubleshooting

v1.2.0 uses **DXVK 2.7.1 only** for every driver. **Graphics → Vulkan Driver** chooses the Vulkan driver only: Auto, Turnip, System, or an imported Custom driver. Use **Import Vulkan Driver (.zip / .so)** to add one and **Remove Custom Driver** to remove it.

## Tested and unproven

- **Tested route:** imported Turnip on the author's Redmi Turbo 4 Pro / Adreno 825. CI #127 log and screenshots proved Win-FG + SGSR1 active and clean Lara in the tested scenes.
- **Unproven:** DXVK 2.7.1 on the Qualcomm System driver, bundled Turnip on other GPUs, other phones, and long-session stability.

Do not treat an older v1.1.0 System-driver report as v1.2.0 proof; v1.1.0 used a different graphics backend.

## Black screen or slow first launch

The first launch per driver can compile shaders/pipelines and load slowly, and cold caches can make the first gameplay session load textures slowly. Give it time, then judge a later launch.

If black screen, hang, or crash repeats, do not keep changing settings at random. Note the exact driver, resolution, preset, Anti-Aliasing, Win-FG, and Upscaling, then export one fresh log.

## Logs

Use **Options → Export Log (GitHub)**. Logs export to Download. Attach the exported log and, if anything renders, a screenshot showing the HUD.

Release loggers are off by default, but crash/fatal information, fatal AOT miss, launch identity, and the diagnostic header are kept. Never attach game files, saves, or caches.

## Cache and saves

**Options → Clear AOT Cache** keeps saves, but deletes AOT and graphics caches, so the next launch precompiles and warms shaders again. Only clear it when asked or when the cache itself is the suspect.

Saves are in private app storage (`data/data`). In-place updates keep them; uninstalling deletes them.

https://github.com/Rinto02/shadow-of-the-tomb-raider-android
