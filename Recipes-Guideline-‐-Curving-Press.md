# type 

vintageimprovements:curving

# ingredients

Items or tags

# results

list of items

# mode  - optional

Defines curving head, which is used for craft

1 - convex curving head (default value)

2 - convcave curving head

3 - W-shaped curving head

4 - V-shaped curving head

# itemAsHead - optional

Defines item, which used as custom curving head, in priority over mode. Item must have vintageimprovements:curving_heads tag

# conditions - optional

list of conditions

# example

Iron Sheet curving recipe

```
{
	"type": "vintageimprovements:curving",
	"mode": 1,
	"ingredients": [
		{
		  "tag": "forge:plates/iron"
		}
	],
	"results": [
		{
		  "item": "minecraft:bucket"
		}
	]
}

{
	"type": "vintageimprovements:curving",
	"itemAsHead": "minecraft:nether_star",
	"ingredients": [
		{
		  "tag": "forge:gems/diamond"
		}
	],
	"results": [
		{
		  "item": "minecraft:emerald"
		}
	]
}
```