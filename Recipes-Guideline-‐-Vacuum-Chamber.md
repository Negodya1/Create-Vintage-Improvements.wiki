# type 

vintageimprovements:vacuumizing

# ingredients

list of items or/and tags

# results

list of items

_Despite the fact that the Vacuum Chamber is Basin processinng block, it can't work with fluids in current version of the mod_

# processingTime - optional

default value = 20

# conditions - optional

list of conditions

# example

Powder Snow vacuumizing recipe

```
{
	"type":"vintageimprovements:vacuumizing",
	"ingredients": [ 
		{
			"item": "minecraft:bucket"
		},
		{
			"item": "minecraft:snow_block"
		}
	],
	"results": [
		{
			"item": "minecraft:powder_snow_bucket",
			"count": 1
		}
	],
	"processingTime": 600
}
```