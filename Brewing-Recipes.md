With this mod you can also add brewing recipes.
Quick example:

```json
{
	"type": "nbtcrafting:brewing",
	"base": {
		"item": "minecraft:stone"
	},
	"ingredient": {
		"item": "minecraft:stick"	
	},
	"result": {
		"item": "minecraft:player_head",
		"data": {
			"display": {
				"Name": "nametaginput"
			},
			"SkullOwner": "Siphalor"
		}
	}
}
```
Brew sticks into cobblestone to get some cool playerheads :P

`base` and `ingredient` are ingredients and can be an array of entries with items, tags and data.
`result` is just an output stack.

These three objects support [[Dollars]] with the variable name `this` referencing the old stack in the path notation.