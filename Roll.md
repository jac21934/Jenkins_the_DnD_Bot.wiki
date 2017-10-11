# The Roll Command
The roll command handles all the dice rolling that happens in a DnD game. It can roll arbitrary dice with arbitrary modifiers, as well as intelligently roll stat or skill checks for players.

## Use:
### Rolling dice
The roll command can roll arbitrary number of dice with arbitrary sides using the notation <# of dice>d<# of sides>. If you are only roling one die, you can exclude the first number and just write d<# of sides>. 

For example:

`\roll 3d13`

Will produce something similar to:

    Rolling 3d13 for The DM
    -----------------------
    4
    10
    8
    -------
    Sum: 22

Jenkins returns 3 "rolls" of a thirteen sided die (i.e. three random integers drawn from the range [1,13]) and then sums the result. If you want to suppress the individual results add the `sum` flag to the end

`\roll 3d13 sum`

    Rolling 3d13 for The DM
    -----------------------
    Sum: 22

d20's are handled somewhat specially due to their importance in the game. Whenever a d20 rolls a 20 or a 1, the result is highlighted by \*Crit\* or \*Crit Fail\* respectively. Additionally, only d20's can be rolled with advantage or disadvantage, but that is covered later.

#### Crit Example:

    \roll d20
    Rolling 1d20 for The DM
    -----------------------
    20 *Crit*

#### Crit Fail Example:

    \roll d20
    Rolling 1d20 for The DM
    -----------------------
    1 *Crit Fail*



### Adding modifiers

Most die rolls in DnD are rarely used on their own, and usually have many different modifiers added to them. Any additional modifiers that you want to put on the roll can simply be added to the invocation. For instance if I wanted to roll a 2d12's with a +5 modifier, I would write:

`\roll 2d12+5`

    Rolling 2d12+5 for The DM
    -------------------------
    7
    1
    -------------
    Sum: 8
    Modifier: 5
    Total Sum: 13

If there are many modifiers on the same roll, I can just add them all on and Jenkins will take care of the rest:

`\roll 2d15 +5 -10 +7 -3`

    Rolling 2d15-1 for The DM
    -------------------------
    14
    15
    -------------
    Sum: 29
    Modifier: -1
    Total Sum: 28
### Advantage and Disadvantage
Sometimes rolls in DnD are done with advantage (where you roll two dice and take the highest result) or disadvantage (where you roll two dice and take the lowest). Advantage and disadvantage only apply to rolls of d20's.

To roll with advantage or disadvantage just add `adv` or `dis` to the end of a d20 roll. The full words `advantage` and `disadvantage` work as well, as will any alias defined in aliases.json.

#### Advantage Example:

`\roll d20+5 adv` 

    Rolling 1d20+5 with advantage for The DM
    ----------------------------------------
    12
    14
    -------------
    Max: 14
    Modifier: 5
    Total Sum: 19

#### Disadvantage Example:

`\roll d20 -3 dis`

    Rolling 1d20-3 with disadvantage for The DM
    -------------------------------------------
    14
    9
    ------------
    Min: 9
    Modifier: -3
    Total Sum: 6

For both cases Jenkins will return the max or min respectively with all additional modifiers added to it.

### Skill checks
Jenkins stores all the players stats, skills, and modifiers so rolling any skill check can be easily streamlined.

To roll a skill check and have Jenkins automatically calculate all necessary modifiers, simply write `\roll <skill>`, where `<skill>` is either the full name of the skill or any alias of it listed in aliases.json. Typically, the first three letters of the skill are used as an alias. 

For example, if I wanted to roll an acrobatics check:

`\roll acr`
 
    Rolling 1d20+12 for The DM
    --------------------------
    19
    -------------
    Modifier: 12
    Total Sum: 31

Jenkins parses this command and looks up my modifier for acrobatics and adds it to a d20 roll. Becuase I am The Dungeon Master, it is quite high.  Any of the above modifiers work in conjunction with this.

`\roll acr +7 adv`

    Rolling 1d20+19 with advantage for The DM
    -----------------------------------------
    12
    2
    -------------
    Max: 12
    Modifier: 19
    Total Sum: 31

Additionally, this is not limited to just skills. You can roll any atribute like Strength(str) or Dexterity(dex), as well as Initiative(init).

If you have any additional bonuses to any statistic that Jenkins keeps track of, and you have recorded it in your [notes](https://github.com/jac21934/Jenkins_the_DnD_Bot/wiki/Notes), this will be automatically added to your modifier.