# Spawner Plugin Wiki

## Overview
The **Spawner Plugin** allows Minecraft server admins to create configurable mob spawners with conditions such as player proximity, entity limits, spawn intervals, and optional self-destruction upon reaching a spawn limit.

## Features
- **Custom Spawners**: Admins can create spawners using a command.
- **Configurable Conditions**:
  - Entity type
  - Activation radius
  - Active spawn limit
  - Spawn interval
  - Total spawn limit
  - Auto-destruction upon reaching the spawn limit
- **Tab Completion**: Supports suggestions for all parameters while typing commands.
- **Multi-Language Support**: Messages are stored in language files and configurable.

---

## Commands
### **/getspawner** *(Admin Command)*
**Usage:**
```
/getspawner <entity> <radius> <activeLimit> <interval> <spawnLimit> <destroyOnLimit>
```
**Parameters:**
- `<entity>`: The type of entity to spawn. *(Auto-completes with valid entity names.)*
- `<radius>`: Activation radius in blocks.
- `<activeLimit>`: Maximum number of spawned entities allowed at once.
- `<interval>`: Spawn interval in ticks.
- `<spawnLimit>`: Total number of spawns before destruction. `0` for unlimited.
- `<destroyOnLimit>`: `true/false` - Whether the spawner should be destroyed after reaching spawn limit.

Example:
```
/getspawner ZOMBIE 20 10 40 50 true
```
*(Creates a spawner for zombies with a 20-block radius, max 10 entities, spawns every 40 ticks, destroys itself after 50 spawns.)*

### **/listspawners** *(Admin Command)*
Displays a list of all active spawners with their settings.

### **Destroying Spawners**
To destroy a spawner, simply right-click it while sneaking.

---

## Configuration
### **config.yml**
```yaml
language: "en"  # Set the language file
```

### **Language Files** *(Located in `plugins/SpawnerPlugin/language_<lang>.yml`)*
Example `language_en.yml`:
```yaml
no_spawners: "&cNo spawners have been placed."
spawner_list_header: "&6--- Spawner List ---"
spawner_list_entry: "&eSpawner at {location} -> &bEntity: {entity} &a(Limit: {limit})"
spawner_removed: "&cSpawner removed at {location}."
command_only_players: "&cOnly players can execute this command."
spawner_received: "&aYou received a custom spawner!"
spawner_item_name: "&6Custom Spawner"
```

---

## Installation
1. Download the latest `SpawnerPlugin.jar`.
2. Place it in your server's `plugins/` folder.
3. Restart the server.
4. Edit `config.yml` and language files as needed.
5. Use `/getspawner` to create custom spawners!

---

## Future Features
- GUI-based configuration
- More conditions for spawning
- Integration with permission systems

For issues and suggestions, visit the **GitHub Issues** page.

