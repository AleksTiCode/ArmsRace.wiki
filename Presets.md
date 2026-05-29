# 📋 Ready-to-use Presets

Don't want to configure everything from scratch? Copy one of our fully working templates into your `config/armsrace/lobby.json` file. 

*(Don't forget to change the `x, y, z` coordinates to match your actual server world!)*

---

## 🗡️ Vanilla (All Base Parameters)
This config demonstrates **all possible core parameters**, including global items, enchantments, and custom NBT tags. Perfect for vanilla servers without weapon mods.

<details>
<summary><b>Click to expand Vanilla Config</b></summary>

```json
[
  {
    "templateId": "vanilla_arena",
    "displayName": "§a§lVanilla Arms Race",
    "minPlayers": 2,
    "maxPlayers": 10,
    "warmup": true,
    "warmupTime": 30,
    "instantRespawn": true,
    "allowBlockBreaking": false,
    "lobbyCoord": { "world": "minecraft:overworld", "x": 0.0, "y": 100.0, "z": 0.0 },
    "additionalItems": [
      { "id": "minecraft:cooked_beef", "count": 64, "slot": 8 }
    ],
    "maps": [
      {
        "id": "classic_map",
        "name": "Classic Arena",
        "teams": [
          { "teamId": "red", "colorCode": "§c", "spawns": [ { "x": 10.0, "y": 64.0, "z": 10.0 } ] },
          { "teamId": "blue", "colorCode": "§9", "spawns": [ { "x": -10.0, "y": 64.0, "z": -10.0 } ] }
        ]
      }
    ],
    "weapons": [
      {
        "options": [
          { 
            "id": "minecraft:diamond_sword", 
            "enchantments": [ { "id": "minecraft:sharpness", "level": 2 } ], 
            "nbt": "{Unbreakable:1b}" 
          }
        ]
      },
      {
        "options": [
          { 
            "id": "minecraft:bow", 
            "enchantments": [ { "id": "minecraft:infinity", "level": 1 } ],
            "additionalItems": [ { "id": "minecraft:arrow", "count": 1, "slot": 9 } ]
          }
        ]
      }
    ],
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
  }
]
```
</details>

---

## 🔫 TaC:Z Competitive (Modded Guns)
If you are using the **Timeless and Classics Zero (TaC:Z)** mod, you can use specialized parameters like `taczData` (to configure attachments, fire modes, and initial ammo) and `ammoData` (for ammo boxes). 

*(Note: You can still use the `nbt` parameter for any other mods!)*

<details>
<summary><b>Click to expand TaC:Z Config</b></summary>

```json
[
  {
    "templateId": "tacz_arena",
    "displayName": "§a§lVanilla Arms Race",
    "minPlayers": 2,
    "maxPlayers": 10,
    "warmupTime": 30,
    "lobbyCoord": { "world": "minecraft:overworld", "x": 0.0, "y": 100.0, "z": 0.0 },
    "additionalItems": [
      { "id": "minecraft:cooked_beef", "count": 64, "slot": 8 }
    ],
    "maps": [
      {
        "id": "classic_map",
        "name": "Classic Arena",
        "teams": [
          { "teamId": "red", "colorCode": "§c", "spawns": [ { "x": 10.0, "y": -58.0, "z": 113.0 } ] },
          { "teamId": "blue", "colorCode": "§9", "spawns": [ { "x": -16.0, "y": -58.0, "z": 110.0 } ] }
        ]
      }
    ],
    "weapons": [
      { "options": [ { "id": "tacz:modern_kinetic_gun", "taczData": { "gunId": "tacz:ai_awp", "ammo": 5, "fireMode": "SEMI", "scope": "tacz:scope_standard_8x" } } ] },
      { "options": [ { "id": "tacz:modern_kinetic_gun", "taczData": { "gunId": "tacz:ak47", "ammo": 30, "fireMode": "AUTO" } } ] },
      {
        "options": [
          { "id": "tacz:modern_kinetic_gun", "taczData": { "gunId": "tacz:m4a1", "ammo": 30, "fireMode": "AUTO", "muzzle": "tacz:muzzle_silencer_ursus" } },
          { "id": "tacz:modern_kinetic_gun", "taczData": { "gunId": "tacz:aug", "ammo": 30, "fireMode": "AUTO" } }
        ]
      },
      { "options": [ { "id": "tacz:modern_kinetic_gun", "taczData": { "gunId": "tacz:m249", "ammo": 75, "fireMode": "AUTO" } } ] },
      { "options": [ { "id": "tacz:modern_kinetic_gun", "taczData": { "gunId": "tacz:ump45", "ammo": 25, "fireMode": "AUTO" } } ] },
      { "options": [ { "id": "tacz:modern_kinetic_gun", "taczData": { "gunId": "tacz:deagle", "ammo": 7, "fireMode": "SEMI" } } ] },
      { "options": [ { "id": "tacz:modern_kinetic_gun", "taczData": { "gunId": "tacz:taurus943", "ammo": 8, "fireMode": "SEMI" } } ] },
      { "options": [ { "id": "tacz:modern_kinetic_gun", "taczData": { "gunId": "tacz:m1014", "ammo": 6, "fireMode": "SEMI" } } ] },
      {
        "options": [
          {
            "id": "minecraft:golden_sword",
            "enchantments": [ { "id": "minecraft:sharpness", "level": 1 } ]
          }
        ]
      }
    ]
  }
]
```
</details>

## 👮 CS2 VERSION (with other mods)
You need: 
* [Miklos' Military Armor](https://www.curseforge.com/minecraft/mc-mods/miklos-military-armor)
* [[UNOFFICIAL] LesRaisins Tactical Equipements 1.21.1 NeoForge](https://modrinth.com/mod/lr-tactical-1.21.1)
* [[TaCZ] LesRaisins Append Pack](https://modrinth.com/mod/lesraisins-weapon)
* [[Tacz]Maxstuff](https://modrinth.com/mod/maxstuff)
* [[TACZ] Endless Ammo](https://modrinth.com/mod/tacz-endless-ammo)
* and also [TaCZ](https://modrinth.com/mod/tacz-1.21.1)

<details>
<summary><b>Click to expand CS2 Config</b></summary>

```json


<details?
