# type 

vintageimprovements:hammering

# ingredients

List of items and/or tags

# results

List of items

# hammerBlows - optional

How much hammer blows needed to finish a recipe

Default value = 1

# anvilBlock - optional

Defines block, which used instead of anvil. Block item must have vintageimprovements:custom_hammering_blocks tag

# conditions - optional

List of conditions

# example

Snow vibrating recipe

```
{
	"type": "vintageimprovements:hammering",
	"hammerBlows": 3,
	"ingredients": [
		{
		  "tag": "forge:ingots/netherite"
		}
	],
	"results": [
		{
		  "item": "vintageimprovements:netherite_sheet"
		}
	]
}
```