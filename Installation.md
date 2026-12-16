# Installation

## What you need

- The v1.2.0 APK from the repository Releases page
- Your own legal PC copy of *Shadow of the Tomb Raider*, containing `SOTTR.exe` and the `.tiger` data archives (about 40 GB)
- Plenty of free storage, and the phone plugged in for the first launch

No game files are included in the APK, and this wiki does not link to game downloads.

## Import

1. Install the APK. Stable signing means v1.2.0 installs in place over v1.1.0.
2. Open **Options**.
3. Choose **Choose Folder** for your PC installation folder, or **Choose Data Pack (ZIP)** for a ZIP of your own copy.
4. Wait for the import to finish, then use **Start** on the home screen.

## First launch and AOT

On first launch the phone harvests and precompiles your own `SOTTR.exe` to ARM64, locks the local AOT cache, and only then enters the game. This can take minutes and the phone will get warm. Later launches load from cache.

Execution is cache-only: no compile-on-miss and no JIT fallback during gameplay. A later unharvested target can still fail loudly by name as an AOT miss; if that happens, export the log and report it.

The first launch per Vulkan driver can also compile shaders/pipelines and load textures slowly. Judge smoothness on a later launch.

## Saves and updates

Saves stay in private app storage (`data/data`). In-place updates keep them; **uninstalling deletes them**. Clearing the AOT cache in Options keeps saves, but the next launch precompiles again and graphics caches are cleared too.

https://github.com/Rinto02/shadow-of-the-tomb-raider-android
