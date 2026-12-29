# Create Aero :3 — Modpack Manifest Repository

Live repository for **Create Aero :3** (`Minecraft 1.21.1` / `NeoForge 21.1.268`):
- **Manifest URL:** `https://raw.githubusercontent.com/TheDartFrog/minecraft-modpack-modlist/main/manifest.json`
- **Drop-In Updater JAR:** [`updater/`](updater/) *(download `modpack-updater-1.4.0.jar` and place it in your `mods/` folder)*

## Player & Server Setup

1. Create or open a **Minecraft `1.21.1` + NeoForge `21.1.268`** profile/instance (CurseForge, PrismLauncher, Modrinth App, vanilla NeoForge, or dedicated server).
2. Download the `.jar` from [`updater/`](updater/) and drop it into the root `mods/` folder.
3. Launch Minecraft (or start the dedicated server) — the repository URL is baked into the `.jar`, so mods sync automatically into `pack-mods/` before NeoForge loads them.
   - **Self-updating:** Future updater releases pushed to `updater/` + `manifest.json` activate automatically on launch inside `pack-mods/.updater/` (zero restarts, never touches `mods/`).
   - **Optional mods:** Players can toggle optional client mods (Iris, Distant Horizons, maps, etc.) from the **"Pack Mods"** button on the Main Menu.

## Publishing a Modpack Update

1. Update mods in your local PrismLauncher instance (or add custom `.jar`s to `jars/`).
2. Bump `"packVersion"` and `"changelog"` in `pack-overrides.json` (and add any new optional-mod descriptions/sides).
3. Regenerate and validate `manifest.json` from the parent workspace:
   ```bash
   python3 tools/generate_manifest.py --instance "/home/dartfrog/.local/share/PrismLauncher/instances/Create Aero -3"
   python3 tools/validate_manifest.py --check-urls
   ```
4. Commit and push `pack-repo/` to `main`.
   - **Clients** see the update prompt on their next launch and download changes *before* NeoForge loads mods (zero restart needed).
   - **Dedicated Server** detects server-side modpack updates in the background, pre-downloads verified `both + server` mods, warns players in chat, and cleanly stops after 15 seconds so the host service restarts it automatically (client-only mod updates do not restart the server).

## Publishing an Updater Self-Update

1. Bump `mod_version` in `mod/gradle.properties` and build:
   ```bash
   cd mod && ./gradlew buildReleaseJar
   ```
2. Copy the new JAR into `pack-repo/updater/` and update `manifest.json`'s `"updater"` block:
   ```bash
   python3 tools/publish_updater.py
   ```
3. Commit and push `pack-repo/` to `main`. Existing clients and servers pick up the new engine automatically on their next boot.

## Mod Sides & Optionality

- `"side": "both"` — Installed on both clients and the dedicated server.
- `"side": "client"` — Installed only on players' clients (never on the server).
- `"side": "server"` — Installed only on the dedicated server (e.g., `zombienautilusfix`).
- `"optional": true` — Appears in the client Main Menu **"Pack Mods"** toggle screen.
