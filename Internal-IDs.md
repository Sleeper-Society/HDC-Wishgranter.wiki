NOTE! Status effect IDs appear to depend on what keyword is using them. Different ones have different numbers for the effect used.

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
|Depletable|type 18|Any power
|Add Damage|type 22|Any power
|Pierce| type 26| |
|Retaliate|type 29|variant 1|
|When hit with damage: Gain Status|type 33|status ID and power
|On Reinforce Timer: Gain Status|type 34|status ID and power
|Gain Status |type 35 |status ID and power
|Stealth |type 44|Any power
|Add effect power|type 49|Any power| only seen on tech in base game, not yet tested on ships
|Mercenary | type 57 |variant 1 
|[Unknown] | type 63 | force_anim|Likely used for animations? Does not display on card.
|Apply random Status|type 79|any power|Used by Hazardous Goods

# Apply keyword status effect IDs
|Effect Name |Internal ID |Effect Power | Extra arguments/Notes |
|:-:|:-:|:-:|:-:|
|Energize/EMP|1| Any
|Shield/Contain|2| Any
|Hypershield/Hypercontain|3|Any
|Cauterize/Rad|4|Any
|Defense Mines/Intercept Mines|5|Any
|AM Ammo/AM Seed|6|Any
|Fighter Escort/Fighter Strafe|7|Any|"effect_anim" with an animation defined in data.js and code0.js
|Bomber Escort/Bomber Target|8|Any|"effect_anim" with an animation defined in data.js and code0.js
|Repair Bots/Salvage Bots|9|Any
|EM Flares/EM Chaff|10|Any
|Overdrive/Cascade|11|Any
|Precision Targeting/Target Lock|12|Any
|Armor Reinforce/Armor Strip|13|Any
|Security/Boarders|14|Any
|Optimize/Hack|15|Any
|Stealth|100|Any
|Entangled|101|1
|Fast Deploy/Depletable(?)|102|?|102 and 1000 appear together on Bulk Launch Prep, needs testing to determine which is which
|Add Point defense|103|Any (including negative values)
|Add Pierce|104|1
|Add Scrambled|105|1
|Add Salvo(?)|106|Any|Appears only on Barrage Rig, which also has a mysterious type 60 effect
|Engineer Class V42 random Status|110|1(?)
|Fast Deploy/Depletable(?)|1000|?|102 and 1000 appear together on Bulk Launch Prep, needs testing to determine which is which
