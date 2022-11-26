# Active Effects syntax

Fields with multiple words have no spaces and all lowercase

## Base Values (soak, parry, armoredsoak, willpower, etc)
system.(name).value.(system.soak.value)

## Motes
system.motes.peripheral.value

system.motes.personal.value

## Health
PC: system.health.one.value (Same for other values, zero,one,two,four)

NPC: system.health.value

## Attributes/Ability
system.attributes.(name).value

system.abilities.(name).value

system.pools.(name).value

## Experience
system.experience.(standard or exalt).value

## Craft
system.craft.(experience or slots).(name).value