The Traveller's Compass points to a random biome or structure within its search pool, the contents of which can be heavily customised by users, modders and modpack developers!

_From here onwards, 'search object' is taken to mean a biome or structure that the compass can look for._

## Determining Potential Search Objects
When a compass is generated, it chooses a random search object to locate in the nether from a predefined pool of biomes/structures. This pool can be filled in one of two ways:
1. **Static**: The whitelist defines which specific search objects should be included in the pool.
2. **Dynamic**: The compass automatically finds all possible biomes/structures that can generate in the nether, and adds them to the pool - except for any specific search objects defined in the blacklist.

By default, biomes are found dynamically whereas structures are defined statically. This is because many mods and datapacks create 'structures' that are more like minor landscaping features, where it doesn't make sense for a compass to point to them - it isn't nearly as safe to automatically find them as it is for modded biomes. However, this can be changed in the config:

```
["Piglin Traveller"]
	#This config option determines which biomes the Traveller's Compass can point to.
	#If enabled, it will only point to biomes in the "piglinproliferation:travellers_compass_whitelist" biome tag.
	#If disabled, it will point to all biomes except those in the "piglinproliferation_travellers_compass_blacklist" biome tag.
	"Should the Traveller's Compass only search for biomes in the whitelist?" = false
	#This config option determines which structures the Traveller's Compass can point to.
	#If enabled, it will only point to biomes in the "piglinproliferation:travellers_compass_whitelist" structure and structure_set tags.
	#If disabled, it will point to all biomes except those in the "piglinproliferation_travellers_compass_blacklist" structure and structure_set tag.
	"Should the Traveller's Compass only search for structures in the whitelist?" = false
	#Range: 0.0 ~ 9000.0
	"Chance of Piglin Traveler spawning with crossbow" = 0.5
```

## Whitelist/Blacklist Structure


The whitelist/blacklist contents are data-driven, and determined by tags. There are three separate types of whitelist and blacklist, corresponding to each search object type (`biome`, `structure`, and `structure_set`). They all use the ID `piglinproliferation:travellers_compass_[whitelist/blacklist]` inside their respective folders. The file path of each tag is listed below:
* `data/piglinproliferation/tags/worldgen/biome/travellers_compass_whitelist.json`
* `data/piglinproliferation/tags/worldgen/biome/travellers_compass_blacklist.json`
* `data/piglinproliferation/tags/worldgen/structure/travellers_compass_whitelist.json`
* `data/piglinproliferation/tags/worldgen/structure/travellers_compass_blacklist.json`
* `data/piglinproliferation/tags/worldgen/structure_set/travellers_compass_whitelist.json`
* `data/piglinproliferation/tags/worldgen/structure_set/travellers_compass_blacklist.json`

_Note: You might wonder why there is an extra type of list for `structure_set` - internally, any structure sets added to these lists will have all of the structures inside them added to the structure whitelist/blacklist._

## Localisation

The localised name for the search object shown in the compass description is determined by the following logic. Say we have the in-game object ID `testmod:spongebob_squarepants` for either a biome or a structure - the compass will:
1. Check the translation key `item.piglinproliferation.travellers_compass.desc.[biome/structure].testmod.spongebob_squarepants`. If no translation is found:
2. Check the translation key `[biome/structure].testmod.spongebob_squarepants`. If no translation is found:
3. Take the path of the ID (`spongebob_squarepants`), replace the underscores with spaces, and capitalise each word to get "Spongebob Squarepants".

The idea behind this is that you can always override the automated logic by creating a key under `item.piglinproliferation.travellers_compass.desc.[biome/structure].[namespace].[path]`, in case it produces a weird result. `[biome/structure].[namespace].[path]` is checked because this is the format that Minecraft uses for biomes (e.g. `biome.minecraft.crimson_forest`), so most mods will likely follow it. Minecraft has no default localisations for structures, so `structure.[namespace].[path]` will fail, and a fallback has to be used instead; assuming that the ID matches the actual name and that each word is separated by an underscore, we can get a plaintext name for the structure from its ID.

However, this doesn't work for any other languages, and it fails if a mod/datapack doesn't follow the regular naming convention. If you're trying to make a structure compatible with the Traveller's Compass, it's always ideal to create a `item.piglinproliferation.travellers_compass.desc.[namespace].[path]` translation to avoid these issues.