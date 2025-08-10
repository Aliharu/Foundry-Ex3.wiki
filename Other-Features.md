# Template Importer

The template importer allows for the copy and paste of exalted charm and QC characters to make foundry items

If importing a Spell or Charm simply copy pasting the text should work,  Just make sure the minimum requirements are on the same line (Matching the placeholder template) as page breaks will cause the importer to fail. 

For QCs things are a little more complicated.

After pasting the text into the importer make the following changes

- Add the name on the first line

- Weapons, Actions, and Intimacies do not have lines between them.  All other items such as charms and spells do.

- Make sure certain text is on the same line.  All of the intimacies content should be on one line.  Weapons can take up to 2 lines before they break.  

- Charms and spells should work without edits to their content other than putting spaces between them.  Do not remove line breaks from charms and spells as this can break the importer.

- Non intimacy items like charms, spells, merits, and special abilities require a space between them to work.

- If the import fails, check for inconsistencies.  Some stat blocks have inconsistent formatting such as using a comma instead of a semicolon to separate content.  This will make the formatter fail.

## Common Statblock pitfalls that the importer has a hard time with
* The attack importer checks for parentheses to see where the damage value is located so additional parentheses can mess with the importer.
* Some statblocks have typos.  Some charms are missing a colon after the end parentheses, make sure each charm has a parentheses at the end of it.  The importer uses this colon to check if the "data" portion of the charm is done and the charm description begins.
* Remove any text after health levels such as "Character will run when"
* Make sure attacks and charm headers are only two lines long
* Remove poisons from attacks
* Ravana Quin's statblock in Ex3 Core Rules uses a different format than both Adversaries and QCs and will need major edits to work with the importer.
* For intimacies both the formatting in the Dragonblooded/Lunars books and the Core book and HDNP should work.

## Individual Statblock Issues (Work In Progress)

### Ex3 Core

#### Fogshark
The Evasion/Parry line is below the Soak/Hardness line, it needs to be above it to work 

#### War Ghost
Replace the Soak/Hardness Special with Soak/Hardness: 0/0

#### Greenmaw
Attack (Tail slam) 10 dice (Damage 17) should be Attack (Tail slam): 10 dice (Damage 17)

#### Tidemare
Billowing Veil Defense (5m, 2i; Reflexive; Instant; Essence 1: needs to be Billowing Veil Defense (5m, 2i; Reflexive; Instant; Essence 1):

# Item Search

Item search button at the bottom of the compendium tab.  Will search compendium and world items.
![](https://github.com/Aliharu/Foundry-Ex3/blob/main/assets/wiki-images/item_search.PNG)

# Saved Rolls
When you open the dice roller, you can save the configuration for your character using the 'save' button at the top of the dialogue box.  Allows for easy access to charm combos.