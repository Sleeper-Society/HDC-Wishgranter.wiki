# Status Effect IDs [OUTDATED, these appear to be inconsistent between keywords]

|Effect Name |Internal ID |Effect Power |
|:-:|:-:|:-:|
|EMP/Energize|1| 1
|Shield/Contain|2| Any
|Hypershield/Hypercontain|3|Any
|Overdrive/Cascade|11|Any
|Effect Power|99|Any
|Entangled|101|1

# Keyword IDs
|Effect Name |Internal ID |Arguments | Notes|
|:-:|:-:|:-:|:-:|
|Apply Status|type 1|status ID and power
|When hit with damage, Apply Status/On death, Apply Status|type 3| status ID and power| Seemingly inconsistent, sometimes seems to apply status power on hit, sometimes equal to damage taken on hit
|Artillery|type 4|variant 4
|Gain Status on Deploy|type 7|status ID and power
|Apply Status to nit in front|type 11| status ID and power
|Scatter|type 12|999999 power
|Self-destruct|type 14|999999 power
|Depletable|type 18|any power
|Pierce| type 26| |
|Retaliate|type 29|variant 1|
|On Reinforce Timer: Gain Status|type 34|status ID and power
|Gain Status |type 35 |status ID and power
|Add effect power|type 49|any power| only seen on tech in base game, not yet tested on ships
|Mercenary | type 57 |variant 1 
|[Unknown] | type 63 | force_anim|Likely used for animations? Does not display on card.
|Apply random Status|type 79|any power|Used by Hazardous Goods

# Apply keyword status effect IDs
|Effect Name |Internal ID |Effect Power | Extra arguments |
|:-:|:-:|:-:|:-:|
|Energize/EMP|1| Any
|Shield/Contain|2| Any
|Hypershield/Hypercontain|3|Any
|Cauterize/Rad|4|Any
|Defense Mines/Intercept Mines|5|Any
|AM Ammo/AM Seed|6|Any
|Fighter Escort/Fighter Strafe|7|Any|"effect_anim" with an animation defined in data.js and code0.js
|Bomber Escort/Bomber Target|8|Any|"effect_anim" with an animation defined in data.js and code0.js
|EM Flares/EM Chaff|10|Any
|Overdrive/Cascade|11|Any
|Precision Targeting/Target Lock|12|Any
|Armor Reinforce/Armor Strip|13|Any
|Security/Boarders|14|Any
|Optimize/Hack|15|Any
|Entangled|101|1
|Add Point defense|103|Any (including negative values)
|Engineer Class V42 random Status|110|1(?)
