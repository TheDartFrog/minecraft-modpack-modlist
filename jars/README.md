# Bundled Mod JARs & License Notices

This folder contains mod `.jar` files hosted directly alongside `manifest.json` using `"type": "repo_relative"` entries:

| File | Mod | Side | License | Upstream / Notice |
| :--- | :--- | :--- | :--- | :--- |
| `zombienautilusfix-1.21.1-1.0.0.jar` | Zombie Nautilus Jockey Fix | `server` | MIT | Custom server helper mod by the pack author |
| `aeroportals-1.21.1-1.4.1.jar` | Create: AeroPortals | `both` | PolyForm Shield 1.0.0 & PolyForm Perimeter 1.0.0 | See `licenses/aeroportals-LICENSE.md` |
| `altered_aether-1.5.2.jar` | Altered Aether | `both` | GPL-3.0-or-later | Upstream source: <https://github.com/LincStoel/altered-aether> — see `licenses/altered_aether-LICENSE` |

## Required Notices

- **Create: AeroPortals:**
  `Required Notice: Copyright 2026 Saymayhem LLC (https://github.com/breakinblocks/AeroPortals)`
  Terms: <https://polyformproject.org/licenses/shield/1.0.0> and <https://polyformproject.org/licenses/perimeter/1.0.0> (full text in `licenses/aeroportals-LICENSE.md`).
- **Altered Aether:**
  Distributed under the GNU General Public License v3.0 or later (full text in `licenses/altered_aether-LICENSE`). Corresponding source code is hosted at <https://github.com/LincStoel/altered-aether>.

> **Reminder:** Never commit third-party **All Rights Reserved (ARR)** `.jar` files into a public GitHub repository. For any future ARR CurseForge mod whose author blocks third-party API downloads, use `"type": "manual"` in `manifest.json` so the updater prompts players to download it from CurseForge directly.
