Nbt Crafting is a mod which finally introduces nbt-related recipes.

## Recipe Output

Basically every recipe output has an additional `data` property:

```json
{
	"type": "crafting_shapeless",
	"ingredients": [
		{
			"item": "minecraft:apple",
		}
	],
	"result": {
		"item": "minecraft:diamond_axe",
		"data": ...
	}
}
```

The data attribute represents the items nbt tag in JSON.

It may look like this:

```json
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
```

## Recipe Ingredients

See [here](Ingredients).