# Dice Roll Triggers

Unlike typical dice bonuses dice roll triggers are triggered at a specific part of a roll and added at that point instead of when an item is added to a roll.

Dice roll triggers can have "Bonuses" and "Requirements" a bonus is something that roll does, and the requirement is something that needs to happen for the bonus to be added for example you could have bonus "+5 Damage" and requirement "Withering Attack"

## Trigger time

The trigger time selector is for when the trigger is added.  This is important for things that trigger before dice are rolled or after dice are rolled.

**Before Roll**: This will trigger right before the dice pool is assembled.  When the dice pool is assembled it checks for things like "flurry penalty" and other dice modifiers.  For attacks "dice rolled" means the accuracy roll.

**After Roll**: This will trigger right after the dice are rolled but before anything is done with the results.

**Before Defense Applies**: This will trigger after the attacks second prompt but before defense is applied to the roll.

**Before Damage Roll**: Same as before roll but for the damage roll on an attack.

**After Damage Roll**: Same as after roll but for the damage roll on an attack.

**Before Damage Applies**: Before any damage automations are applied to the target

**After Damage Applies**: After any damage automations are applied to the target

**When item added**: Will trigger when the item is added to the roll.

## Actor
The Actor field is for very specific circumstances.  If the field is changed to "Target/Attacker" it will use that target for formula automations instead of the charm owner.

## Requirement Mode
By Default all requirements need to be met for the trigger to add bonuses.  Setting requirement mode to "OR" makes it so only 1 requirement needs to be met.

## Bonus Formatting
Certain bonuses require certain formatting to work.  A lot of bonuses use typical dice roll formulas but there are some special instances listed below.

Bonuses have "Effects" and "Values" the effect is the type of bonus being added and the value is what the value is.

For values that are "True or False" such as "Roll Twice" any value will set it to true except putting false which will set the value to false.

## Special Cases
Certain Effects have special value formatting which will be listed below.

### Double Success and Damage Double Success
You can input a number "9" or if the Doubles bonus is capped you can format it like "9 cap 4" or "9 cap Essence"

### Reroll Die Face
For "Rerolls 6s until they cease to appear" you put the number that is being rerolled so for example "6".  If the item only rerolls a certain amount of dice the format is "6 cap 3" or "6 cap essence" as an example using formulas.

### Full Excellency
If this bonus exists in the trigger it will trigger a full excellency.  If "Free" is typed into the value it will not cost motes otherwise it will.  It will add dice up to the current die cap.  Currently this only supports exalts that have a consistent excellency such as Solars and Dragonblooded and Lunars which will assume you add a 5 dot attribute as a second attribute.

### Health Cost
Uses a format like how its displayed in the book charm costs so "1b" or "2a"

### Add or Spend Aura
Type the name of the element "fire" "air" etc. 'any' will trigger on any element

### Trigger on Tens / Trigger on Nines and Tens
Valid values are
damage
extraSuccess
ignoreHardness
postSoakDamage
rerolllDie
restoreMote

### Specific Die Face Effect

This requires some special formulas.

face:effect:cap(optional):precedence(optional)

**Face**: Determines what die face the effect should trigger on
**Effect**: What effect should happen on that die face
**Cap**: Optional field, What the cap is, the max number allowed for this charm. (Leave blank or put 0 for no cap), Cap can use other formula values like 'essence'
**Precedence**: Optional field, if exists it will mean this triggers even on rerolled dice

**Effects List**: 'damage', 'postsoakdamage', 'extrasuccess', 'ignorehardness', 'restoremote', 'soak', 'defense', 'subtractinitiative', 'subtractsuccesses', 'reducedamage'

You can add a "-" to make all values equal less than the number count or "+" to make all numbers equal or higher count such as "9+" for 9s and 10s.

**Damage Effects List**: 'subtracttargetinitiative', 'subtractdamagesuccesses'

Examples

9-restoremote
Restore motes on 9s.  Does not trigger on rerolled dice.

10:damage:3:precendence
On 10s add 1 damage die with a max of 3.  Will trigger even on rerolled dice

1:soak:0:precedence
On 1s add 1 soak with no cap (0 is no cap)

2-:soak
2s and 1s add soak

8+:damage:3
8s, 9s, 10s add damage.  Capped at 3

### Set Damage Type
Valid inputs are bashing, lethal, and aggravated

### Trigger on Tens Damage
Currently the only valid input is subtractTargetInitiative

### Display Message
This is a special bonus, it does not effect the roll in any way but will display a message below the dice roll results.  Useful for if you want to declare a special effect when a condition is met that cannot be easily automated in game.

## Requirement Formatting.

Requirements have a requirement and a value.  Similar to bonuses.  Special cases are listed below.

### Attack Type
Accepts withering, decisive, and gambit as values

### Item Added Amount
Will check how many times the item has been added to the roll.  For if the item had different effects with different costs.

### Martial Arts Level
Valid inputs are standard, terrestrial, and mastery.

### Sidereal Martial Art Enlightenment
No value needed, checks if your character has this prerequisite.

### Material Resonance/Standard/Dissonance
Valid inputs are all the magical materials.

### Formula
This is a catch all for most character stat checks.  For example "parry > 3" or would check if the character has a parry greater than 3.  "initiative > target-initiative" would check if your initiative is greater than the target initiative.
The formula for this is "formula mod formula" with valid mods being ">, <, <=, >=, !=, =="

These formulas only work on number values like "parry" and not on non number values like "caste".

### Has Status and Target Has Status
Checks if you have a certain specific status such as "prone" or "hidden"

Valid statuses

aiming, prone, lightcover, heavycover, fullcover, grappled, grappling, disarmed, fulldefense, surprised, bleeding, poisoned, burning, dematerialized, blind, paralyzed, entangled, mounted, hidden, incapacitated

### Range
Uses range inputs such as "close" and "extreme"

### Classifications
Used for character classifications

Uses creatureofdarkness, demon, enemyoffate, fae, ghost, mortal, spirit, undead