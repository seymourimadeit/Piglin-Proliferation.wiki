The biomes and structures that the Traveler's Compass looks for can be heavily customised by users, modders and modpack developers!

_From here onwards, 'search object' is taken to mean a biome or structure that the compass can look for._

## Determining Potential Search Objects
When a compass is generated, it chooses a random search object to locate in the nether from the `#piglinproliferation:travelers_compass_search` biome and structure tags. The default biome tag adds all biomes in `#c:is_nether` (or `#minecraft:is_nether` in 1.20.1), which means any modded biomes in that tag will be searched for as well. If you want to exclude a biome from this, override the tag using `remove:true` (a feature added by Forge/NeoForge to allow removing from tags without fully replacing them), like so:
```json
{
   "remove": true,
   "values": [
      "mymod:custom_biome"
   ]
}
```

However, there is no overarching tag for nether structures, and it would not be safe to try to get them automatically because some mods use structures for minor decorative features. In order to allow the Piglin Traveler to search for a modded structure, you need to add it to the structure tag the normal way:
```json
{
   "replace": false,
   "values": [
      "mymod:custom_structure"
   ]
}
```


## Localisation

The localised name for the search object shown in the compass description is determined by the following logic. Say we have the in-game object ID `testmod:spongebob_squarepants` for either a biome or a structure - the compass will:
1. Check the translation key `item.piglinproliferation.travellers_compass.desc.[biome/structure].testmod.spongebob_squarepants`. If no translation is found:
2. Check the translation key `[biome/structure].testmod.spongebob_squarepants`. If no translation is found:
3. Take the path of the ID (`spongebob_squarepants`), replace the underscores with spaces, and capitalise each word to get "Spongebob Squarepants".

The idea behind this is that you can always override the automated logic by creating a key under `item.piglinproliferation.travellers_compass.desc.[biome/structure].[namespace].[path]`, in case it produces a weird result. `[biome/structure].[namespace].[path]` is checked because this is the format that Minecraft uses for biomes (e.g. `biome.minecraft.crimson_forest`), so most mods will likely follow it. Minecraft has no default localisations for structures, so `structure.[namespace].[path]` will fail, and a fallback has to be used instead; assuming that the ID matches the actual name and that each word is separated by an underscore, we can get a plaintext name for the structure from its ID.

However, this doesn't work for any other languages, and it fails if a mod/datapack doesn't follow the regular naming convention. If you're trying to make a structure compatible with the Traveller's Compass, it's always ideal to create a `item.piglinproliferation.travellers_compass.desc.[namespace].[path]` translation to avoid these issues.