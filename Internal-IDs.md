NOTE! This page is actively under construction: See new developments in [Developer Advice](https://github.com/Hederarch/HDC-Modloader/wiki/Developer-Advice#card-effects)

# Keyword IDs
|Effect Name |Internal ID |Arguments | Notes|
|:-:|:-:|:-:|:-:|
|Apply Status|type 1|status ID and power
|[Unknown]|type 2|variant 0.5|found on EM Dreadnought
|Rush|type 2|variant 1, power 1
|Boss/Elite indicator|type 2|variant 8, power ???| power ranges from 0.5 to 2, don't know what the difference is
|Deal xPower damage from Crit effects|type 2|variant 9, any power
|Erratic|type 2|variant 10, any power
|Retreat|type 2|variant 12| as seen on enemy units, don't know if friendly retreat functions differently
|Drop SRM equal to damage dealt xPower|type 2| variant 14, any power|found on GP Negotiator along with a mysterious type 100 variant 6 power -3 effect
|Gain Damage when repaired at Max Hp|type 2| variant 16, any power(?)
|[Unknown]|type 2|variant 17| found on Strike Fighters
|When no allies remain, gain effect power|type 2| variant 18, any power(?)
|Nova|type 2|variant 20, any power
|When hit with damage, Apply Status/On death, Apply Status|type 3| status ID and power| Seemingly inconsistent, sometimes seems to apply status power on hit, sometimes equal to damage taken on hit
|Low Range|type 4|variant 1
|Range Limit 1|type 4|variant 2
|Range Limit 2|type 4|variant 3
|Artillery|type 4|variant 4
|Target suffers Damage|type 5|Any power
|Gain Status on Spawn|type 7|status ID and power
|High Readiness|type 8| variant 1
|Megaship indicator|type 8| variant 2
|Construct indicator (hidden)|type 8| variant 3
|Cargo indicator|type 8| variant 4
|Strike indicator|type 8| variant 5
|Priority|type 8|variant 6|found on Evac Displacer along with a type 100 variant 13 power 2 effect
|Apply Status to unit in front|type 11|status ID and power
|Scatter|type 12|999999 power
|Self-destruct|type 14|999999 power
|Scrambled|type 16
|Depletable|type 18|Any power
|Add Damage|type 22|Any power
|Count Timer up|type 24|Any power
|Pierce| type 26| |
|Increase Max Timer|type 27|Any power
|Retaliate|type 29|variant 1|
|EM Adaptation(?)|type 31|variant 1, any power| found on Lane-Guard Terminator, which has no EM adaptation
|When hit with damage: Gain Status|type 33|status ID and power
|On Reinforce Timer: Gain Status|type 34|status ID and power
|Gain Status |type 35 |status ID and power
|All strikes in hand gain X AM ammo|type 37|variant 1, any power
|X strikes in hand gain fast deploy |type 37|variant 2, any power
|Rapid|type 38
|On Death: Apply Status to Elite Ally|type 39|variant 4, status ID and power| found on Lane-Guard Scanner, which uses Status 12.1 to apply Precision Targeting
|apply X if target has EMP/flares|type 40|status, any power|untested with status other than 1 (EMP)
|Create (unaffected by effect power?)|type 41|variant 0, any power, card_id
|Create (affected by effect power?)|type 41|variant 0.5, any power, card_id
|Create (second card?)|type 41.1|card_id| found on medium carrier, which uses it to create it's bomber card
|Remove|type 42
|On deploy: Gain Status|type 43|status ID and power
|Stealth |type 44|Any power
|Add effect power|type 49|Any power| only seen on tech in base game, not yet tested on ships
|Mercenary | type 57 |variant 1 
|Unload|type 58|Any power
|[Unknown] | type 63 | force_anim|Likely used for animations? Does not display on card.
|Gain Effect Power on draw|type 65|variant 99
|Phase Change (?)|type 69|Variant|Variant 1 is CEO phase 2, Variant 2 is Franchise phase 2, Variant 3 is Resource Manager phase 2, Variant 4 is Shift Manager phase 2, Variant 5 is Consumer phase 2|
|Gain on discard|type 70|status, any power| status 107 is multistrike, while 107.1 is multi action, untested with others
|Gain Effect Power on discard|type 75|variant 2, any power
|X Offense|type 79|status, any power|tested with status 1(EMP) and 2(Shield)
|Apply random Status|type 79|Any power|Used by Hazardous Goods
|[Unknown]|type 100|variant 6, power -3?|Used by GP Negotiator
|Set max timer to X|type 100|variant 11, any power|Once used on ancient battleship, still works
|[Unknown]|type 100|variant 13|found on Evac Displacer along with an unknown type 8 variant 6 effect
|If Hacked: Attack Self|type 100|variant 21
|Dormant|type 100|variant 25, any power
|Add Bot Efficiency|type 100|variant 34, any power
|Generator X|type 100|variant 40, any power
|Commander designator (?)|type 101|cmd_id, cmd_comms, cmd_tier, cmd_ability|cmd_id and cmd_comms take the same string of the internal commander name, cmd_tier seems to always be 2, cmd_ability is exclusive to flock nemesis and is equal to 1, though changing that number does not appear to do anything

# 'Apply' keyword status effect IDs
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
|Add Stealth|100|Any
|Add Entangled|101|1
|Add Fast Deploy/Depletable(?)|102|?|102 and 1000 appear together on Bulk Launch Prep, needs testing to determine which is which
|Add Point defense|103|Any (including negative values)
|Add Pierce|104|1
|Add Scrambled|105|1
|Add Salvo(?)|106|Any|Appears only on Barrage Rig, which also has a mysterious type 60 effect
|Add Multistrike|107|Any
|Add Bonus Action|107.1|Any
|Add Mass Produced|108|1
|Add Integration|109|Any|effect power other than 1 still shows no number, but it will apply the extra integration
|Engineer Class V42 random Status|110|1(?)
|Add Fast Deploy/Depletable(?)|1000|?|102 and 1000 appear together on Bulk Launch Prep, needs testing to determine which is which
|Add Rapid|1001|1

# 'When hit with Damage: Apply' keyword status effect IDs
There are only a few examples of these effects in the code. Unfortunately, other status effects do not seem to work with this keyword out-of-the-box (attempted with: Cascade, Boarders, Add Entangled, Add Scrambled)
|Effect Name |Internal ID |Effect Power | Extra arguments/Notes |
|:-:|:-:|:-:|:-:|
|Energize/EMP|1| Any
|Shield/Contain|2| Any
|Shield/Contain|2.1| Any| found on containment decoy
|AM Ammo/AM Seed|6|Any
|Precision Targeting/Target Lock|12|Any
|Optimize/Hack|15|Any

# 'Gain Status on spawn' keyword status effect IDs
|Effect Name |Internal ID |Effect Power | Extra arguments/Notes |
|:-:|:-:|:-:|:-:|
|Shield/Contain|2| Any
|Hypershield/Hypercontain|3|Any
|Defense Mines/Intercept Mines|5|Any
|Fighter Escort/Fighter Strafe|7|Any|"effect_anim" with an animation defined in data.js and code0.js
|Bomber Escort/Bomber Target|8|Any|"effect_anim" with an animation defined in data.js and code0.js
|Repair Bots/Salvage Bots|9|Any
|EM Flares/EM Chaff|10|Any
|Security/Boarders|14|Any|GP Acquisitions has this at power 2, but does not seem to spawn with security
|Optimize/Hack|15|Any