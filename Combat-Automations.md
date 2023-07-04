# Combat Automations

## Attacks
When a weapon is added to a character you can make withering and decisive attacks with it.

![](https://github.com/Aliharu/Foundry-Ex3/blob/main/assets/wiki-images/withering_attack.PNG)

## Targeting
You can target an enemy by right clicking and then clicking the target icon as an owner/GM or touch right clicking as a player.
When an enemy is targeted defensive values will be set on the roll dialogue such as soak or defense.  Preset effects such as Full Defense will have their bonuses apply automatically.

![](https://github.com/Aliharu/Foundry-Ex3/blob/main/assets/wiki-images/target.PNG)

Successful Withering attacks will alter the initiative values in the combat tracker, successful decisive attacks will alter the HP in the combat tracker.

Battlegroups will be taken into account with changes such as them not taking withering damage.

Onslaught will be added on targeted foes.  Each point on onslaught will decrease evasion and parry by 1.  Onslaught will be cleared when a characters turn is started.

![](https://github.com/Aliharu/Foundry-Ex3/blob/main/assets/wiki-images/initiative.PNG)

The Sun icon will set the current turn to that character, doing this will remove onslaught and defense penalties.

When the "Next Round" button is clicked on characters it will restore 5 motes to each character in the combat.

## Poison

When poison is added to a weapon it will apply to a character struck by a successful decisive attack using that weapon.

Once applied when a new combat round begins the poison will take effect.  Dealing damage.

The poison will also apply a dice penalty to all rolls

The difficulty field does not do anything with automations and is just for viewing

## Sequencer/J2BA

In the "effects" tab of attacks you can set different effects to use with sequencer.  On attacks a certain macro will trigger the effect between the token rolling the attack and the targeted token.  Preset effects will work but you can input your own effects.  Non-Preset effects may not work or look good depending on what was inputted.

For Attack animations to work

-You must have the actor sheet open from the token by double clicking the token.

-You must be targeting another token

-Only attacks that hit the target will trigger the animation

-Make sure the setting in settings is set to true to enable the animations

This feature requires the Sequencer module.  Preset effects all use the J2BA free tier module.