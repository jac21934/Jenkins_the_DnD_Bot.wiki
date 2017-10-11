# The Stats Command
The stats command shows all the Ability and non-skill scores for a character.
## Use
The stats command can be invoked on its own to show the stats of the PC of whoever calls it. If the player with the account linked to Torvold calls `\stats` with no arguments, Jenkins would return Torvold's stats:

`\stats`

    Torvold                      Level 8                      Barbarian
    -------------------------------------------------------------------
    AC = 15   |   INIT = 2   |   SPD = 40   |   PER = 14   |   HP = 74
    -------------------------------------------------------------------
    STR = 18 (4)
    DEX = 14 (2)
    CON = 14 (2)
    INT = 9 (-1)
    WIS = 12 (1)
    CHA = 13 (1)
    ---------------------
    Proficiency Bonus = 3

Additionally, anyone else can see Torvold's stats by invoking the command with his name. Capitalization is not important.

`\stats torvold`

    Torvold                      Level 8                      Barbarian
    -------------------------------------------------------------------
    AC = 15   |   INIT = 2   |   SPD = 40   |   PER = 14   |   HP = 74
    -------------------------------------------------------------------
    STR = 18 (4)
    DEX = 14 (2)
    CON = 14 (2)
    INT = 9 (-1)
    WIS = 12 (1)
    CHA = 13 (1)
    ---------------------
    Proficiency Bonus = 3

If one of the PCs has a very long multi part name like "Ushi Zaostrenni", only the first name is needed to view their stats.

`\stats ushi`

    Ushi Zaostrenni                    Level 8                    Ranger
    --------------------------------------------------------------------
    AC = 16   |   INIT = 4   |   SPD = 30   |   PER = 14   |   HP = 52
    --------------------------------------------------------------------
    STR = 14 (2)
    DEX = 18 (4)
    CON = 11 (0)
    INT = 15 (2)
    WIS = 12 (1)
    CHA = 11 (0)
    ---------------------
    Proficiency Bonus = 3

