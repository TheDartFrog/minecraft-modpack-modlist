# Create Aero :3 — Modpack Manifest Repository

This folder is ready to be pushed directly as its own **public GitHub repository** (e.g. `https://github.com/<your-user>/create-aero-pack`).

## Quick Publish Setup

1. Create a new public repository on GitHub (for example, `create-aero-pack`).
2. Push the contents of this `pack-repo/` folder to its `main` branch:
   ```bash
   cd pack-repo
   git init -b main
   git add .
   git commit -m "Initial Create Aero :3 manifest (v1.0.0)"
   git remote add origin https://github.com/<your-user>/create-aero-pack.git
   git push -u origin main
   ```
3. Your live manifest URL is:
   ```
   https://raw.githubusercontent.com/<your-user>/create-aero-pack/main/manifest.json
   ```
4. Set that URL in `config/modpack-updater.json` (or rebuild the mod with `-PmanifestUrl=<url>` so the default URL is baked into the `.jar`).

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
   - **Dedicated Server** broadcasts an in-chat update alert while running and syncs `both + server` mods automatically on its next boot.

## Mod Sides & Optionality

- `"side": "both"` — Installed on both clients and the dedicated server.
- `"side": "client"` — Installed only on players' clients (never on the server).
- `"side": "server"` — Installed only on the dedicated server (e.g., `zombienautilusfix`).
- `"optional": true` — Appears in the client Main Menu **"Pack Mods"** toggle screen.
