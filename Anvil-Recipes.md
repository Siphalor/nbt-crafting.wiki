## About
Nbt Crafting gives you the *magical* ability to forge items to a different result in anvils.

## The JSON
Anvil recipes are of the type `nbtcrafting:anvil`. They have a `base` [[ingredient|Recipe Ingredients]] (the left slot in the GUI) and an `ingredient` [[ingredient|Recipe Ingredients]] which is the "modifier" for the base stack.
The [[result|Recipe Output]] is defined in the `result` object.

There is also an optional `levels` property defining the amount of experience levels the forging process costs the player.

## Example
```json
{
	"type": "nbtcrafting:anvil",
	"base": {
		"item": "minecraft:stone_sword"
	},
	"ingredient": {
		"item": "minecraft:cyan_dye"
	},
	"result": {
		"item": "minecraft:diamond_sword"
	},
	"levels": 10
}
```