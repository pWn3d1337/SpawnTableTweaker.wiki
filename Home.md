Allows to add Entity spawn entries and remove them from craftttweaker.

Requires Crafttweaker obviously.

Example .zs script:
```import mods.spawntabletweaker;

spawntabletweaker.addSpawn("minecraft:zombie_pigman", 20, 1, 1, "MONSTER", ["minecraft:plains"]);


spawntabletweaker.addSpawnTagsBlacklist("minecraft:villager_golem", 20, 1, 1, "MONSTER", ["NETHER","END"]);

spawntabletweaker.removeSpawn("minecraft:sheep", "CREATURE", ["minecraft:plains"]);

spawntabletweaker.removeSpawn("minecraft:enderman", "MONSTER");

spawntabletweaker.addSpawnTagsWhitelist("techguns:supermutantbasic", 5, 1, 1, "MONSTER", ["END"]);```
