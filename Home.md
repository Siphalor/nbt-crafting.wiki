Welcome to the Nbt Crafting wiki!

Nbt Crafting is a mod which finally introduces nbt-related recipes.

For detailed information see [[Recipe Output]] and [[Recipe Ingredients]].

You might also want to add [[Brewing Recipes]], [[Cauldron Recipes]] or [[Anvil Recipes]].

This is a quick example:

```json
{
	"type": "crafting_shapeless",
	"ingredients": [
		{
			"item": "minecraft:diamond_sword",
			"data": {
				"require": {
					"Damage": "$..40"
				}
			}
		},
		{ "item": "minecraft:diamond" }
	],
	"result": {
		"item": "minecraft:diamond_axe",
		"data": {
			"display": {
				"Name": "{\"text\":\"Battle Axe\"}"
			},
			"Enchantments": [
				{
					"id": "minecraft:sharpness",
					"lvl": 10
				}
			]
		}
	}
}
```