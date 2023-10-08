# Dice Roller

## Base Rolls
Base rolls are general rolls, using this is recommended because foundry does not support double successes by default.  You can access base rolls using the d10 icon at the top of character sheets or the icon here.
![](https://github.com/Aliharu/Foundry-Ex3/blob/main/assets/wiki-images/base_roll_button.PNG)

## Ability rolls
A roll supports many of the dice tricks in Exalted Third Edition.

![](https://github.com/Aliharu/Foundry-Ex3/blob/main/assets/wiki-images/ability_roll.PNG)


## Resource Costs
Resource costs can be set on rolls.  This will subtract these values from your character when this is rolled.  Useful for charm costs and calculating anima gain.

![](https://github.com/Aliharu/Foundry-Ex3/blob/main/assets/wiki-images/roll_mote_cost.PNG)


## Charm Support
Charms can be added to rolls.  Values can be set on charms to add certain dice tricks or dice/successes and costs such as motes to rolls.

![](https://github.com/Aliharu/Foundry-Ex3/blob/main/assets/wiki-images/add_charm_roll.PNG)

# Charm Macros
Charm macros are an advanced feature that requires some knowledge of javascript to implement.  However if you know this then the potential functionality of charms will increase greatly allowing you to automate various effects.

## Basics
There are various kinds of macros (Pre-Roll, Post-Roll, Attack, and Damage)

* Preroll macros will trigger after the "roll" button is clicked but before foundry rolls the dice
* Postroll macros will trigger right after a roll and all other dice tricks have been calculated but before the roll does anything else like adding/removing motes or moving on to damage on attacks.
* Damage macros are the same as postroll macros but only trigger on damage rolls
* Attack rolls are special, they are tied to weapon items not charms and trigger after attacks.

## Data
You can access any data in the macro that the dice roller normally can.  If you want to see an in depth list you can add console.log(this.object) and then hit f12 in foundry to open the console and see the output.  The data is in JSON format.

Some basics for what data does what
* this.actor: Accesses the actor, the character making the roll.
* this.object: Any other data from the attack bonus to any charms added
* this.object.target is used for targets.  If multiple people are targeted the roller does the attack roll and macro on each one using this object.