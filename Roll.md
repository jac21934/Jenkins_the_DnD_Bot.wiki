# The Roll Command
The roll command handles all the dice rolling that happens in a DnD game. It can roll arbitrary dice with arbitrary modifiers, as well as intelligently roll stat or skill checks for players.

## Use
### Rolling dice
The roll command can roll arbitrary number of dice with arbitrary sides using the notation <# of dice>d<# of sides>. For example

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

d20's are handled somewhat specially due to their importance in the game. Whenever 

### Adding modifiers


### Skill checks

### Advantage and Disadvantage