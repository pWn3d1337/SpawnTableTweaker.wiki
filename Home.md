Allows to add Entity spawn entries and remove them from craftttweaker.

Requires Crafttweaker obviously.

General Syntax:
spawntabletweaker.addSpawn("modid:registryname", weight(int), min mobs (int), maximum mobs (int), CREATURE_TYPE, [biome names Array]);  
  
Creature type is an enum and must be passed as string with one of the 4 values: "MONSTER", "CREATURE", "AMBIENT" or "WATER_CREATURE";  
  
Example .zs script:
```import mods.spawntabletweaker;

//spawns zombie pigmans in plains biomes
spawntabletweaker.addSpawn("minecraft:zombie_pigman", 20, 1, 1, "MONSTER", ["minecraft:plains"]);

//adds iron golem spawns to all biomes without the biome dictionary tags "nether" and "end"
spawntabletweaker.addSpawnTagsBlacklist("minecraft:villager_golem", 20, 1, 1, "MONSTER", ["NETHER","END"]);

//remove sheeps from the plains biome
spawntabletweaker.removeSpawn("minecraft:sheep", "CREATURE", ["minecraft:plains"]);

//remove enderman from ALL biomes
spawntabletweaker.removeSpawn("minecraft:enderman", "MONSTER");

//add modded npcs to spawn in all biomes with tag "END"
spawntabletweaker.addSpawnTagsWhitelist("techguns:supermutantbasic", 5, 1, 1, "MONSTER", ["END"]);```
