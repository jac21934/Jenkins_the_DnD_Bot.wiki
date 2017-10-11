# The Gold Command
The gold command is used to store and interact with all the gold that is shared by the party. Gold that PCs have in their personal "accounts" is (mostly) manipulated via the [mygold](https://github.com/jac21934/Jenkins_the_DnD_Bot/wiki/Mygold) command.

Gold is kept track of to two decimal places, for coppers and silvers, and then rounded down.
## Use:
### Viewing Party Gold
The simplest way to use the gold command is with no arguments. This simply reports the amount of gold the party has shared.

`\gold`

`Total gold: 10150.00gp`

### Adding and Subtracting Gold
Gold can be added and subtracted from by passing the amount to the command with the appropriate sign in front of it.

`\gold + 3000`

    Adding 3000.00gp
    Total gold: 13150.00gp

Any number of additions and subtractions can be made at the same time:

`\gold + 3000 - 1792 + 800 - .3`

    Adding 2007.70gp
    Total gold: 12157.70gp

### Dividing Amongst the Party

### Moving Gold To and From Personal Account
