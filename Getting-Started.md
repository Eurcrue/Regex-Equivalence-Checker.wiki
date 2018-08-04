There are two text fields in the starting window, labeled `Regex 1` and `Regex 2`. To check if two regex are equivalent, type in one regex in the `Regex 1` text field and the other in the `Regex 2` text field. Press the `Check` button to get a result.

## Syntax
The syntax for this program only include the characters in the program-specified alphabet, parentheses, and the three operators described in [_What is a Regular Expression?_](https://github.com/Eurcrue/Regex-Equivalence-Checker/wiki/What-is-a-Regular-Expression%3F). Do not include spaces, and use parentheses to change precedence.

## Results

After the check button is pressed, red or green text will appear next to it. This text is the result. Next to it will either be `equal`, `unequal`, or `error`. Among the results, only `equal` is colored green, and the other two are colored red. When the result is red text, there is an accompanying elaboration of the result. The elaboration that comes with `unequal` will provide a string that one of the regex accepts and the other does not, proving their inequality. The elaboration that comes with `error` shows which regex the program cannot understand.

### Sources of Error

There are not that many sources of error. A source of error is that the text field is left empty. If the check is for the empty string use the character `~`, to represent the empty string. Another source of error is unrecognizable characters. Unrecognizable characters are characters outside of the operators, parentheses, `~`, and the program-specified alphabet (by default the alphabet only contains `a` and `b`). Finally, if the syntax is invalid, then the program will also throw an error. An alert window will pop up explicating which type of error, if any, is detected in either regex.