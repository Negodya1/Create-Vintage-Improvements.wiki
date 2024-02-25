# type 

vintageimprovements:centrifugation

# ingredients

list of items, tags or/and fluids

# results

list of items or/and fluids

# processingTime - optional

default value = 100

# minimalRPM - optional

default value = 100

# conditions - optional

list of conditions

# example

Mud centrifugation recipe

```
{
	"type":"vintageimprovements:centrifugation",
	"ingredients": [ 
		{
		  "item": "minecraft:mud"
		}
	],
	"results": [
		{
			"item": "minecraft:dirt",
			"count": 1
		},
		{
			"fluid": "minecraft:water",
			"amount": 250
		}
	],
	"processingTime": 1000
}
```