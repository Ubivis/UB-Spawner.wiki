# Welcome to the UB-Spawner wiki!
# A tini-tiny Minecraft Plugin, that gives you a custom Spawner with neat features.


## Command: 
/getspawner [entityType] [radius] [limit] [interval] [spawnLimit] [destroyOnLimit]

## Parameters:
     **@param type**           The entity type to spawn. (DEFAULT = ZOMBIE)
     **@param radius**         The radius within which a player must be present. (DEFAULT = 20)
     **@param activeLimit**    Maximum number of entities allowed near the spawner. (DEFAULT = 10)
     **@param interval**       The number of ticks between spawn attempts. (DEFAULT = 20)
     **@param spawnLimit**     The maximum total spawns allowed over the spawner's lifetime (0 = unlimited). (DEFAULT = 0)
     **@param destroyOnLimit** If true, the spawner destroys itself once spawnLimit is reached. (DEFAULT = FALSE)

Example: To spawn up Skaletons every 20 ticks when a player is up to 15 blocks away until there are 5 Skeletons present and detroys itself when 20 Zombies have been spawned in total

_**/getspawner SKELETON 15 5 40 true**_