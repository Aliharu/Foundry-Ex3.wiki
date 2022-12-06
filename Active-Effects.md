# Active Effects syntax

Fields with multiple words have no spaces and all lowercase

## Base Values (soak, parry, armoredsoak, willpower, etc)
system.(name).value

Example: system.soak.value

## Motes
system.motes.peripheral.value

system.motes.personal.value

## Health
system.health.one.value (Same for other values, zero,one,two,four)

## Attributes/Ability
system.attributes.(name).value

system.abilities.(name).value

system.pools.(name).value

## Experience
system.experience.(standard or exalt).value

## Craft
system.craft.(experience or slots).(name).value

# Preset Effects
These Effects can be set on tokens and have specific effects on the dice roller that match their mechanical effects.  For example Full Defense will give +2 Defense while Surprised will give -2 Defense.