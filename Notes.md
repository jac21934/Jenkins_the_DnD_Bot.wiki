# The Notes Command
The notes command is meant for the player to use to store miscellaneous buffs or details about their characters that are not represented in the stats or skills menus.

The notes command will parse your notes for any +/-NUMBER and any alias/name of any skill or atribute. When the notes command finds these, it appropriately adds or subtracts whatever NUMBER is from that skill/attribute's bonus, which can be viewed with the [bonuses command](https://github.com/jac21934/Jenkins_the_DnD_Bot/wiki/Bonuses).
## Use:
Using the notes command will simply show you notes (if you have any).

`\notes`

    The DM        Notes
    --------------------------
    (1)   This is a note.
    
    (2)   This is also a note.

### Adding Notes
You can add notes with the `add` flag followed by whatever you want to add.

`\notes add Yet another note.`


    The DM        Notes
    --------------------------
    (1)   This is a note.
    
    (2)   This is also a note.
    
    (3)   Yet another note.

### Removing Notes
You can remove notes with the `rm` flag, or any aliases of it in aliases.json, followed the index of the note to be reomoved. Multiple notes can be removed at once by simply listing their indices.

`\notes rm 1 3`

    Removing note (1) from The DM's notes.
    Removing note (3) from The DM's notes.

Using `notes` again shows:

`\notes`

    The DM        Notes
    --------------------------
    (1)   This is also a note.
