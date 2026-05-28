# Configuration Guide ⚙️

Arms Race is entirely driven by its configuration file. Our `ConfigManager` automatically handles the loading and synchronization of your arenas.

**File Location:** `config/armsrace/lobby.json`  
*(Note: If the file is missing, the mod will generate an empty template on startup. You must configure it before playing!)*

## 🏗️ Root Structure (Lobby Template)
The configuration file is a JSON Array containing one or more **Lobbies**. Each Lobby acts as an independent game room.

Here are the core parameters based on the `LobbyTemplate` structure:

```json
[
  {
    "templateId": "main_arena",
    "displayName": "§6§lГОНКА ВООРУЖЕНИЙ",
    "minPlayers": 2,
    "maxPlayers": 10,
    "warmup": true,
    "warmupTime": 60,
    "instantRespawn": true,
    "allowBlockBreaking": false,
    "lobbyCoord": {
      "world": "minecraft:overworld",
      "x": 0.0, "y": 100.0, "z": 0.0
    },
    "maps": [ ... ],
    "weapons": [ ... ],
    "armor": [ ... ],
    "additionalItems": [ ... ]
  }
]
```

### Core Parameters Explained:
* **`templateId`**: Unique string identifier for the lobby.
* **`minPlayers` / `maxPlayers`**: Player limits for the lobby.
* **`warmupTime`**: Duration of the warmup phase (in seconds).
* **`instantRespawn`**: If `true`, players will respawn immediately without clicking the "Respawn" button.
* **`allowBlockBreaking`**: Set to `true` if you want players to be able to destroy the map.
* **`lobbyCoord`**: The exact `SpawnPoint` of the waiting room.

---

## 🗺️ Maps & Teams (`maps`)
When the warmup starts, the lobby randomly selects one of the configured maps from the `maps` list.

Each map contains a list of **Teams** (`TeamTemplate`), which have their own IDs, colors, and spawn points.

```json
"maps": [
  {
    "id": "dust2",
    "name": "Dust II",
    "teams": [
      {
        "teamId": "terrorists",
        "colorCode": "§c",
        "spawns": [
          { "world": "minecraft:overworld", "x": 10.5, "y": 64.0, "z": 20.5, "yRot": 90.0 }
        ]
      }
    ]
  }
]
```
> **💡 Spawn Logic:** The mod uses a *Round-Robin algorithm*. It will distribute players evenly across all available `spawns` points in their team. You can also specify `yRot` and `xRot` to set where the player looks upon spawning!

---

## 🔫 Weapons & Progression (`weapons` & `armor`)
Arms Race uses a tier-based progression system. Each level in the game corresponds to an entry in the `weapons` list (which consists of `WeaponPool` objects).

### Weapon Pools & TaC:Z Integration
Inside each pool, there is an `options` list. This allows you to give specific items, or inject **TaC:Z NBT data** to hand out fully functional guns!

```json
"weapons": [
  {
    "options": [
      {
        "id": "tacz:modern_kinetic_gun",
        "taczData": {
          "gunId": "tacz:ak47",
          "ammoCount": 30
        },
        "additionalItems": [
          {
            "id": "tacz:ammo",
            "count": 60,
            "slot": 9,
            "ammoData": { "ammoId": "tacz:762x39" }
          }
        ]
      }
    ]
  }
]
```
*(Notice how you can use `additionalItems` inside a weapon to immediately give the player extra ammo in a specific inventory `slot`!)*

*(Notice 2: you can also use the nbt parameter to pass the components you need:`{ "options": [ { "id": "lrtactical:melee", "nbt": "{MeleeWeaponId: \"lrtactical:karambit\"}"} ] }`)*

### Armor mechanics (`replacePreviousOnEmpty`)
Armor follows the same `options` logic inside `ArmorPool`.

```json
"armor": [
  {
    "options": [
      {
        "helmet": { "id": "minecraft:iron_helmet" },
        "chestplate": { "id": "minecraft:iron_chestplate" },
        "replacePreviousOnEmpty": true
      }
    ]
  }
]
```
By default (`replacePreviousOnEmpty: true`), the mod will strip old armor when a player levels up if no new armor is provided. Set it to `false` if you want them to keep their previous gear.