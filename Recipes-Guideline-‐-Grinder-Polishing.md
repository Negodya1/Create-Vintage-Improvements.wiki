# type 

vintageimprovements:polishing

# ingredients

1 item or tag

# results

list of items

# processingTime - optional

default value = 20

# speed_limits - optional

default value = 1

in range 0-3

0 - any speed

1 - low speed (16 RPM or less)

2 - medium speed (between 16 and 64 RPM)

3 - high speed (more then 64 RPM)

# conditions - optional

list of conditions

# example

Rose Quartz polishing recipe

```
{
	"type":"vintageimprovements:polishing",
	"speed_limits": 1,
	"ingredients": [
		{
			"item": "create:rose_quartz"
		}
	],
	"results": [
		{
			"item": "create:polished_rose_quartz",
			"count": 1
		}
	],
	"processingTime": 20
}
```