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

The whitelist/blacklist contents are determined by tags for each object type (`biome`, `structure`, and `structure_set`)

