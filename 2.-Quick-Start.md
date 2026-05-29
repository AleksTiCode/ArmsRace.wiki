# Quick Start & Commands 🚀

Setting up your first Arms Race server is easy.

## 🛠️ Installation & First Launch
1. Drop the `armsrace-[version].jar` into your `mods` folder.
2. Start the server. The mod will generate an empty configuration file at `config/armsrace/armsrace_arenas.json`.
3. Set up the [config](Configuration) or use a modified [ready-made preset](Presets).
4. Use `/armsrace reload` to reload the config

## ⌨️ Commands

| Command | Permission Level | Description |
| :--- | :--- | :--- |
| `/armsrace join [id]` | Player | Joins a random lobby, or a specific one if ID is provided. |
| `/armsrace leave` | Player | Leaves the current lobby. |
| `/armsrace start [id]` | Admin | Force-starts the game (bypasses warmup). |
| `/armsrace create [templaeID]` | Admin | Creates a lobby with the selected template. |
| `/armsrace setteam [player] [teamID]`| Admin | Changes the selected player's team.|
| `/armsrace reload` | Admin | Reloads the config. |
| `/armsrace stop` | Admin | Delete lobby. |

> **Note:** Messages and UI automatically adapt to the client's language (English and Russian are supported out of the box)!