The Traveller's Compass points to a random biome or structure within its search pool, the contents of which can be heavily customised by users, modders and modpack developers!

_From here onwards, 'search object' is taken to mean a biome or structure that the compass can look for._

## Determining Potential Search Objects
When a compass is generated, it chooses a random search object to locate in the nether from a predefined pool of biomes/structures. This pool can be filled in one of two ways:
1. **Static**: The whitelist defines which specific search objects should be included in the pool.
2. **Dynamic**: The compass automatically finds all possible biomes/structures that can generate in the nether, and adds them to the pool - except for any specific search objects defined in the blacklist.

By default, biomes are found dynamically whereas structures are defined statically. This is because many mods and datapacks create 'structures' that are more like minor landscaping features, where it doesn't make sense for a compass to point to them - it isn't nearly as safe to automatically find them as it is for modded biomes. However, this can be changed in the config:

```
["Piglin Traveller"]
	"Should the Traveller's Compass only search for biomes in the whitelist? (If disabled, all nether biomes will be eligible except for those in the blacklist)" = false
	"Should the Traveller's Compass only search for structures in the whitelist? (If disabled, all nether structures will be eligible except for those in the blacklist)" = true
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

The localised name for the search object shown in the compass description is determined by the following logic. Say we have the in-game object ID `testmod:spongebob_squarepants` - the compass will:
1. Check the translation key `item.piglinproliferation.travellers_compass.desc.testmod.spongebob`. If no translation is found:
2. If the search object is a biome, check the translation key `biome.testmod.spongebob_squarepants`. If it is a structure or no translation is found:
3. Take the path of the ID (`spongebob_squarepants`), replace the underscores with spaces, and capitalise each word to get "Spongebob Squarepants".

The idea behind this is that you can always override the automated logic by creating a key under `item.piglinproliferation.travellers_compass.desc.[namespace].[path]`, in case it produces a weird result. The reason that `biome.[namespace].[path]` is checked for biomes specifically is because this is the format that Minecraft uses by default, so most mods will likely follow it. There are no default localisations for structures, so a name is created by assuming that the ID matches the actual name and that each word is separated by an underscore. This doesn't work for any other languages, and it fails if a mod/datapack doesn't follow the regular naming convention, so it's only used as a last resort.

If you're trying to make a structure compatible with the Traveller's Compass, it's always ideal to create a `item.piglinproliferation.travellers_compass.desc.[namespace].[path]` key so that it can be translated to other languages.