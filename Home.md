# SpawnerPlugin Wiki

## Overview
SpawnerPlugin is a customizable Minecraft plugin that allows server administrators to create invisible spawners with various conditions such as player proximity, spawn intervals, and maximum spawn limits. The spawners are represented by invisible ArmorStands and can be fully configured using commands and a settings file.

## Features
- Create custom spawners with configurable parameters
- Invisible ArmorStand spawners
- Conditions like player proximity, concurrent spawns, spawn intervals, and spawn limits
- Language file support (multi-language support from `/lang` directory)
- Configurable default values
- Admin commands to get spawner items, list placed spawners with removal buttons, and reload configuration

---

## Commands
### `/getspawner <entityType> <activationRadius> <concurrentSpawns> <spawnInterval> <maxSpawns>`
- **Description:** Gives an admin a spawner item with the specified settings.
- **Parameters:**
  - `entityType` (e.g., `ZOMBIE`, `CREEPER`): The entity to spawn.
  - `activationRadius` (integer): Number of blocks within which a player must be for the spawner to activate.
  - `concurrentSpawns` (integer): Maximum number of entities this spawner can have active at the same time.
  - `spawnInterval` (integer, seconds): Time interval between spawns.
  - `maxSpawns` (integer): Maximum number of entities this spawner can spawn before removing itself.

### `/listspawners`
- **Description:** Lists all active spawners with their location, entity type, and spawn limit.
- **Feature:** Each spawner entry includes a clickable button to remove the spawner from the world.

### `/spawner reload`
- **Description:** Reloads the configuration and language files.
- **Permission:** `spawnerplugin.admin`

---

## Configuration
Located in `plugins/SpawnerPlugin/config.yml`:
```yaml
language: "en"
default_entityType: "ZOMBIE"
default_activationRadius: 10
default_concurrentSpawns: 5
default_spawnInterval: 10
default_maxSpawns: 50
```

---

## Language Files
Language files are stored in the `plugins/SpawnerPlugin/lang` directory. The file format is `language_<code>.yml` (e.g., `language_en.yml`).

Example `language_en.yml`:
```yaml
command_only_players: "This command can only be executed by a player."
getspawner_invalid_entity: "Invalid entity type!"
spawner_item_name: "Spawner"
spawner_lore_entity: "Entity: {entity}"
spawner_lore_radius: "Activation Radius: {radius}"
spawner_lore_concurrent: "Concurrent Spawns: {concurrent}"
spawner_lore_interval: "Spawn Interval (seconds): {interval}"
spawner_lore_maxspawns: "Max Spawns: {maxspawns}"
spawner_received: "Spawner received!"
no_spawners: "No spawners placed."
spawner_list_header: "Active Spawners:"
spawner_list_entry: "- Location: {location}, Entity: {entity}, MaxSpawns: {limit}"
spawner_remove_button: "Remove"
```
Supported Languages:
- English (en)
- German (de)
- Italian (it)
- Korean (ko)
- Simplified Chinese (zh_cn)
- Spanish (es)
- Russian (ru)
- Klingon (tlh) (Manual download here, or will be bundled on the next release)

---

## Permissions
- `spawnerplugin.admin`: Allows access to `/spawner reload` command.

---

## Placing Spawners
1. Use `/getspawner` to obtain a spawner item.
2. Right-click on any block to place the invisible spawner (represented by an ArmorStand).
3. The spawner will spawn entities according to the specified conditions.

---

## Removal
- Spawners are automatically removed when they reach their spawn limit.
- Spawners can be manually removed via the **`/listspawners`** command by clicking the **[Remove]** button next to each entry.

---

## Compatibility
- Built for Minecraft **1.21.4** with Paper API

---

## Support
If you encounter issues, please submit them to the GitHub repository under the **Issues** tab.