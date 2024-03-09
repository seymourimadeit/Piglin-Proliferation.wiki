# WIP - this concerns an unreleased feature and is not finished!

The Traveller's Compass points to a random biome or structure within its search pool - its contents can be heavily customised by users, modders and modpack developers!

## Whitelists vs Blacklists

Both dynamic and static searches for biomes/structures are possible (EXPLAIN), and you can choose which type will be performed in the configuration file:
```
["Piglin Traveller"]
	"Should the Traveller's Compass only search for biomes in the whitelist? (If disabled, all nether biomes will be eligible except for those in the blacklist)" = false
	"Should the Traveller's Compass only search for structures in the whitelist? (If disabled, all nether structures will be eligible except for those in the blacklist)" = true
```

## Tag Structure
_From here on out, 'search object' is taken to mean a biome or structure that the compass can look for._

The whitelist/blacklist contents are data-driven, and determined by tags for each search object type (`biome`, `structure`, and `structure_set`). The `structure_set` lists are empty by default, but if used they will add every structure in their specified sets to the structure lists.


## Localisation

The localised name for the search object shown in the compass description is determined by the following logic. Say we have the in-game object ID `testmod:spongebob_squarepants` - the compass will:
1. Check the translation key `item.piglinproliferation.travellers_compass.desc.testmod.spongebob`. If no translation is found:
2. If the search object is a biome, check the translation key `biome.testmod.spongebob_squarepants`. If it is a structure or no translation is found:
3. Take the path of the ID (`spongebob_squarepants`), replace the underscores with spaces, and capitalise each word to get "Spongebob Squarepants".

The idea behind this is that you can always override the automated logic by creating a key under `item.piglinproliferation.travellers_compass.desc.[ID]`, in case it produces a weird result. The reason that `biome.[namespace].[path]` is checked for biomes specifically is because this is the format that Minecraft uses by default, so most mods will likely follow it. There are no default localisations for structures, so a name is created by assuming that the ID matches the actual name and that each word is separated by an underscore. This doesn't work for any other languages, and it fails if a mod/datapack doesn't follow the regular naming convention, so it's only used as a last resort.