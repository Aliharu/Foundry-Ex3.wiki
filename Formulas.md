Formulas are keys that can be put in active effects fields or trigger numerical fields to use certain number values.

For example "parry" if put in a valid numerical value such as the effect of an Active Effect or a "Dice Modifier" trigger bonus would use the characters parry value.

## Negative Values
Use **-()** around a key to make it a negative.  For example -(parry) would use -3 if the characters parry value is 3

## Target and Attacker
-  Use **target-** in front of a key to make it so it uses a character that is being targeted by FoundryVTT's targeting functionality.  These keys will return 0 if there is no token targeted, if multiple characters are targeted it will use the first one targeted.  This key modifier does not work on Active Effects.
-  Use **attacker-** in front of a key to make it use the "attackers" key.  For example if using a defense charm that subtracts the targets strength from the attack you would use -(attacker-strength).  This key modifier does not work on Active Effects.

## List of Formula Keys
- Most general character fields should work such as attributes, abilities and defensive values.
- Custom Modifiers have a key field that if put in a formula will use the value of that key field.  This also works for custom abilities.
- activationcount:  For charms that can have multiple activations this will use that number if the charm is active.
- evastionpenalty/parrypenalty/defensepenalty/armorpenalty/woundpenalty/onslaught/nonsurprisedevasionpenalty/nonsurprisedparrypenalty: Use these for the various defensive penalties a character might have.
- mountspeedbonus: Use this field for the speed bonus of a characters active mount
- shipmomentum/shipspeed/shipmaneuverability/shiphull/shiphullpenalty: Use these for fields from a ship attached to the character

### The following keys only work in Formulas being used in the dice roller.

- itemadded: The amount of times the charm has been added to the dice roller
- thresholdsuccesses/extrasuccess: The amount of extra/bonus/threshold successes on the current roll.  Does not work on triggers before the dice have been rolled.
- damagedealt: The amount of damage levels (decisive) or initiative damage (withering) dealt.
- craftrating: The craft rating of a craft project roll
- rollsuccesses: The amount of successes on the roll
- unuseddicerollsuccesses: If the dice roller used the "Roll Twice" dice trick.  This uses the number of successes from the dice roll that wasn't used for the final result.
- gambitdifficulty: The difficulty of a gambit being rolled.
- craftobjectives: The amount of craft objectives completed with the roll
- target-defense: Uses the current defense number being used in the roll whether its parry or evasion (or neither)
- overwhelming: Uses the overwhelming value of the current withering attack
- postsoakdamage : Uses the post soak damage of the current withering attack
- rangebands: Uses the range bands as a number starting with 0 for close up to 4 for extreme range.
- baseinitiative: Uses the value the target will reset to after a decisive attack.
- dicecap: Uses the current dice cap the character has (Such as Attribute + Ability for Solars).  This field not work on all exalts.
- weaponaccuracy: In an attack, use the weapon making the attack's accuracy rating.
- rollfaces-: For post roll triggers.  Uses the number of die faces depending on the key inputted.  For example "rollfaces-10" on a roll with 2 10s will return the value "2".  Does not check rerolled dice
- rerollfaces-: Same as rollfaces but checks the die faces of rerolled dice.
- damagerollfaces-: Same as rollfaces but checks the die faces of damage dice.
