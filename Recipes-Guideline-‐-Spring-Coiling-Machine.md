# type 

vintageimprovements:coiling

# ingredients

1 item or tag

# results

list of items

# processingTime - optional

default value = 20

# conditions - optional

list of conditions

# example

Rose Quartz polishing recipe

```
{
	"type":"vintageimprovements:coiling",
	"ingredients": [ 
		{
			"tag": "forge:rods/ostrum"
		}
	],
	"results": [
		{
			"item": "vintageimprovements:ostrum_spring",
			"count": 1
		}
	],
	"processingTime": 120,
	"conditions": [
		{
			"type": "forge:mod_loaded",
			"modid": "ad_astra"
		}	
	]
}
```