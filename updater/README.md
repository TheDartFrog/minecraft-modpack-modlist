# Create Aero :3 — Modpack Auto-Updater JAR

Drop the `.jar` file from this folder directly into your Minecraft `1.21.1` (NeoForge `21.1.268`) instance's root `mods/` folder — works on **CurseForge**, **PrismLauncher**, **Modrinth App**, vanilla NeoForge, and dedicated servers.

## What It Does
- **Baked manifest URL:** Pre-configured for `https://raw.githubusercontent.com/TheDartFrog/minecraft-modpack-modlist/main/manifest.json` — zero manual config editing required.
- **Zero-restart modpack sync:** Downloads and updates pack mods into `pack-mods/` before NeoForge loads mods.
- **Zero-restart self-updating:** Whenever a newer `modpack-updater-<version>.jar` is published here and referenced in `manifest.json`, existing installs automatically download, SHA-512 verify, and activate the new updater engine inside `pack-mods/.updater/` on launch — without ever modifying `mods/` or requiring a manual re-download.
- **Optional client mods UI:** Adds a **"Pack Mods"** button on the Minecraft Main Menu to toggle optional client mods (Iris, Distant Horizons, maps, etc.).
