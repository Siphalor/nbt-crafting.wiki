Dollars are a technology which allows you to use simple mathematical expressions when applying data.

## Usage
In your [[recipe output's|Recipe Output]] and [[recipe remainder's|Recipe Remainders]] data objects you may use dollar notation on every property which is not (recursively) contained in a list.

Dollars are noted as string values on your desired attributes:

```json
"data": {
	"Damage": "$ ...",
	"other": "normal value"
}
```

A dollar is a mathemathical expression with `+`, `-`, `*` and `/` operators as well as parentheses supported.
_**Operator precedence is not supported yet.**_

```json
"data": {
	"Damage": "$ 3 + 5",
	"other": "normal value"
}
```

You can refer to nbt data of items used in the recipe by using path notation.

### Path Notation
Path notation is used to pull data from used items.

Therefore one refers to the ingredient which matches the item. If the ingredient is referred to by using `iX` where `X` is the position of the ingredient in the recipe file starting at 0.

_Exception: [[Brewing Recipes]] use `this` instead of the `iX`-notation._

### Nbt merging/inheriting
You can also merge/copy nbt data from existing items.

Therefore specify a string with the `$` key in the result's data object and use the desired path.
These dollar keys will always target the nbt object that they are defined in.

#### Example
This will add a recipe to modify a diamond_sword with a diamond but keep the name and the damage of the original sword.

```json
{
	"type": "crafting_shapeless",
	"ingredients": [
		{
			"item": "minecraft:diamond"
		},
		{
			"item": "minecraft:diamond_sword"
		}
	],
	"result": {
		"item": "minecraft:diamond_sword",
		"data": {
			"$": "$ i0",
			"some_custom_tag": true
		}
	}
}
```

### Example
The following provides a way of slowly converting a wooden sword to sticks:

```json
{
	"type": "crafting_shapeless",
	"ingredients": [
		{
			"item": "minecraft:wooden_sword",
			"remainder": {
				"item": "minecraft:wooden_sword",
				"data": {
					"Damage": "$ i0.Damage + 2"
				}
			}
		}
	],
	"result": { "item": "minecraft:stick" }
}
```