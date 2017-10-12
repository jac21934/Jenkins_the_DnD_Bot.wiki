# The Bonuses Command
The bonuses command shows all the additional skill/attribute modifiers for a character that have been parsed from their [notes](https://github.com/jac21934/Jenkins_the_DnD_Bot/wiki/Notes).
## Use
The bonuses command can be invoked on its own to show the additional modifiers of the PC of whoever calls it. If the player with the account linked to Torvold calls `\bonuses` with no arguments, Jenkins would return Torvold's bonuses:

`\bonuses`

       Torvold               Bonuses
    -----------------------------
    C| HP                | (0)
    O| AC                | (1)
    M| INIT              | (0)
     | SPD               | (0)
    -----------------------------
    A| STR               | (0)
    T| DEX               | (0)
    T| CON               | (0)
    R| INT               | (0)
     | WIS               | (0)
     | CHA               | (0)
    -----------------------------
    S| STR Saving Throw  | (0)
    T| Athletics         | (0)
    R|                   |
    -----------------------------
    D| DEX Saving Throw  | (0)
    E| Acrobatics        | (0)
    X| Sleight of Hand   | (0)
     | Stealth           | (0)
    -----------------------------
    C| CON Saving Throw  | (0)
    O|                   |
    N|                   |
    -----------------------------
    I| INT Saving Throw  | (0)
    N| Arcana            | (0)
    T| History           | (0)
     | Investigation     | (0)
     | Nature            | (0)
     | Religion          | (0)
    -----------------------------
    W| WIS Saving Throw  | (0)
    I| Animal Handling   | (0)
    S| Insight           | (0)
     | Medicine          | (0)
     | Perception        | (0)
     | Survival          | (0)
    -----------------------------
    C| CHA Saving Throw  | (0)
    H| Deception         | (0)
    A| Intimidation      | (0)
     | Performance       | (0)
     | Persuasion        | (0)
    -----------------------------

The number in the parethesis is that PC's additional modifier for that skill. These are used automatically when Jenkins is asked to [roll a skill](https://github.com/jac21934/Jenkins_the_DnD_Bot/wiki/Roll#skill-checks).

Others can view Torvold's bonuses by invoking bonuses with his name. Capitalization does not matter. Like [stats](https://github.com/jac21934/Jenkins_the_DnD_Bot/wiki/Stats) or [skills](https://github.com/jac21934/Jenkins_the_DnD_Bot/wiki/Skills), if a PC has more than one name, only the first is required.

`\bonuses torvold`

       Torvold               Bonuses
    -----------------------------
    C| HP                | (0)
    O| AC                | (1)
    M| INIT              | (0)
     | SPD               | (0)
    -----------------------------
    A| STR               | (0)
    T| DEX               | (0)
    T| CON               | (0)
    R| INT               | (0)
     | WIS               | (0)
     | CHA               | (0)
    -----------------------------
    S| STR Saving Throw  | (0)
    T| Athletics         | (0)
    R|                   |
    -----------------------------
    D| DEX Saving Throw  | (0)
    E| Acrobatics        | (0)
    X| Sleight of Hand   | (0)
     | Stealth           | (0)
    -----------------------------
    C| CON Saving Throw  | (0)
    O|                   |
    N|                   |
    -----------------------------
    I| INT Saving Throw  | (0)
    N| Arcana            | (0)
    T| History           | (0)
     | Investigation     | (0)
     | Nature            | (0)
     | Religion          | (0)
    -----------------------------
    W| WIS Saving Throw  | (0)
    I| Animal Handling   | (0)
    S| Insight           | (0)
     | Medicine          | (0)
     | Perception        | (0)
     | Survival          | (0)
    -----------------------------
    C| CHA Saving Throw  | (0)
    H| Deception         | (0)
    A| Intimidation      | (0)
     | Performance       | (0)
     | Persuasion        | (0)
    -----------------------------