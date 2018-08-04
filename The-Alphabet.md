## What is the Alphabet?

Spoiler: it is not the ABC's, (it is but not in this context). The Alphabet is a set of characters that the regex you input can search for. By default the Alphabet only contains the characters `a` and `b`. Therefore, regex that match strings containing the character `c` will not be recognized defaultly by the program.

## The Alphabet Menu

The Alphabet Menu is where the user can view and edit the Alphabet. To get to the Alphabet Menu, the user clicks on the top left of the screen, where it says "Options". From there a dropdown menu will appear and the user clicks on "Edit Alphabet" to open the Alphabet Menu.

### Viewing the Alphabet

At the topmost text of the Alphabet Menu, it displays 'Characters:' and to the right of it displays the comma-separated set of characters that are in the Alphabet.

### Editing the Alphabet

Below the text that says `Characters`, there is a text field. The user may type one character in this text field to change the Alphabet. To add the character to the Alphabet, the user clicks on the `Add` button. To remove the character from the Alphabet, the user clicks on the `Remove` button. If a change is incurred to the alphabet, green text will appear under the text field describing the change. If no change is incurred, red text will appear under the text field to elaborate on the reason why no change was incurred.

### Special Characters

These characters cannot be part of the Alphabet as they serve another purpose:
* `|` union operator
* `.` explicit concatenation operator
* `*` Kleene star operator
* `~` Empty String
* `(` and `)`
