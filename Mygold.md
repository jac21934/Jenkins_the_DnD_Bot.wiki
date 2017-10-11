# The Mygold Command
The mygold command is used to store and interact with all the gold that is in a player's personal account.

Gold is kept track of to two decimal places, for coppers and silvers, and then rounded down.
## Use:
### Viewing Your Gold
The simplest way to use the mygold command is with no arguments. This simply reports the amount of gold the player has.

`\mygold`

`The DM's total gold: 10000.00gp`

### Adding and Subtracting Gold
Gold can be added and subtracted from by passing the amount to the command with the appropriate sign in front of it.

`\mygold + 3000`

    Adding 3000.00gp
    The DM's total gold: 13000.00gp
    
Any number of additions and subtractions can be made at the same time:

`\mygold + 3000 - 1792 + 800 - .3`

    Adding 2007.70gp
    The DM's total gold: 12007.70gp
    
### Moving Gold To and From the Shared Account

Players can move gold in the shared account to their personal account and vice versa using the `give` and `take` flags. This is exactly the same as for the [gold](https://github.com/jac21934/Jenkins_the_DnD_Bot/wiki/Gold) command. 

The `give` flag followed by a number will remove that much gold from the player's account (or all of their gold if the number exceeds their balance) and adds it to the shared gold.

`\mygold give 1000`

    The DM has given 1000.00gp to the party.
    Total gold: 11150.00gp

The `take` flag followed by a number will remove that much gold from the party account (or all of the party account gold if the requested number exceeds the balance) and increases the player's personal account by that much.

`\mygold take 1000`

    The DM has taken 1000.00gp from the party.
    Total gold: 9150.00gp


