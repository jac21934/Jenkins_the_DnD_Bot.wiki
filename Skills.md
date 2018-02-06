# The Skills Command
The skills command shows all the skill modifiers and proficiencies for a character.
## Use
The skills command can be invoked on its own to show the skills of the PC of whoever calls it. If the player with the account linked to Torvold calls `\skills` with no arguments, Jenkins would return Torvold's skills:

`\skills`

    Torvold                Skills
    -----------------------------
    S| STR Saving Throw  |*| (7)
    T| Athletics         |*| (7)
    R|                   | |
    -----------------------------
    D| DEX Saving Throw  | | (2)
    E| Acrobatics        | | (2)
    X| Sleight of Hand   | | (2)
     | Stealth           | | (2)
    -----------------------------
    C| CON Saving Throw  |*| (5)
    O|                   | |
    N|                   | |
    -----------------------------
    I| INT Saving Throw  | | (-1)
    N| Arcana            | | (-1)
    T| History           | | (-1)
     | Investigation     | | (-1)
     | Nature            | | (-1)
     | Religion          | | (-1)
    -----------------------------
    W| WIS Saving Throw  | | (1)
    I| Animal Handling   | | (1)
    S| Insight           | | (1)
     | Medicine          | | (1)
     | Perception        |*| (4)
     | Survival          |*| (4)
    -----------------------------
    C| CHA Saving Throw  | | (1)
    H| Deception         | | (1)
    A| Intimidation      |*| (4)
     | Performance       | | (1)
     | Persuasion        | | (1)
    -----------------------------

Asterisks indicate that the PC is proficient in that skill. The number in the parethesis is that PC's modifier for that skill. These are used automatically when Jenkins is asked to [roll a skill](https://github.com/jac21934/Jenkins_the_DnD_Bot/wiki/Roll#skill-checks).

Others can view Torvold's skills by invoking skills with his name. Capitalization does not matter. Like [stats](https://github.com/jac21934/Jenkins_the_DnD_Bot/wiki/Stats), if a PC has more than one name, only the first is required.

`\skills torvold`

    Torvold                Skills
    -----------------------------
    S| STR Saving Throw  |*| (7)
    T| Athletics         |*| (7)
    R|                   | |
    -----------------------------
    D| DEX Saving Throw  | | (2)
    E| Acrobatics        | | (2)
    X| Sleight of Hand   | | (2)
     | Stealth           | | (2)
    -----------------------------
    C| CON Saving Throw  |*| (5)
    O|                   | |
    N|                   | |
    -----------------------------
    I| INT Saving Throw  | | (-1)
    N| Arcana            | | (-1)
    T| History           | | (-1)
     | Investigation     | | (-1)
     | Nature            | | (-1)
     | Religion          | | (-1)
    -----------------------------
    W| WIS Saving Throw  | | (1)
    I| Animal Handling   | | (1)
    S| Insight           | | (1)
     | Medicine          | | (1)
     | Perception        |*| (4)
     | Survival          |*| (4)
    -----------------------------
    C| CHA Saving Throw  | | (1)
    H| Deception         | | (1)
    A| Intimidation      |*| (4)
     | Performance       | | (1)
     | Persuasion        | | (1)
    -----------------------------
