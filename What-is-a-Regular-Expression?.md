## Definition
A Regular Expression is a pattern that a certain string either matches or does not. Typically it is used to search for strings with a certain pattern. Formally a Regular Expression is one of these six things:
1. _a_ from some alphabet
2. _~_ an empty string
3. a null set
4. _R<sub>1</sub> | R<sub>2</sub>_ a union of two Regular Expressions
5. _R<sub>1</sub>R<sub>2</sub>_ a concatenation of two Regular Expressions
6. _R<sub>1</sub><sup>*</sup>_ a Kleene star of a Regular Expression

## Operations
There are three operations that are discussed in the definition. The first operation is called **union**. If Regular Expressions (in short regex) are thought of as a pattern, a **union** of two regex means "or." It is denoted by `|`. So the regex `a|b` can be thought of as strings that are `a` or`b`. 

The next operation is called **concatenation**. **Concatenation** is just a fancy way of saying "put together." It is denoted by putting two regex next to each other (This program also accepts denoting **concatenation** with a `.`). So if you have the regex `(a|b)` and the regex `(c|d)`, then the regex `(a|b)(c|d)`, just searches for a string where the first character is `a` or `b`, and the second character is `c` or `d`.

The last operation is called a **Kleene star**. A **Kleene star** means that the regex can be repeated as many times. It is denoted by `*`. So if you have the regex `a*`, it will match strings with any number of `a`'s. But the entire regex is repeated under a **Kleene star**. That means if you have `(aa)*`, it will match strings with an even number of `a`'s. And if you have `(a|b)*`, it will match strings whose characters are `a` or `b`.

There are other operations such as **complement** and **intersection**, but they are not included in the program. The five operations in the program are the three that are part of the definition, the `+` operator (`[regex]+ = `[regex][regex]*`), and the `?` operator (`[regex]? = [regex]|~` , where `~` is the empty string).

### Precedence

There is an order of operations for regex. Consider the four regex `a|bc`, `(a|b)c`,`bc*`, `and a|bc*`. The order of operations begin with parentheses. Whatever is in parentheses come first. So the regex `(a|b)c` would match strings whose first character is `a` or `b` and whose second character is `c`. The next in the order is **Kleene star**. So the regex `bc*`, will match strings that begin with the character `b` and is followed by any number of `c`'s. After **Kleene star** is **concatenation**, which means that everything precedes **union**. So the regex `a|bc`, would match exactly two strings: `a` or `bc`. And the regex `a|bc*`, would match exactly `a` and what `bc*` matches.

## Equality

This program checks if two regex are equal. So what does that mean? Regex _A_ is equal to regex _B_ if for every string _x_, that _A_ matches, _B_ also matches _x_, and if for every string _y_ that A does not match, _B_ also does not match _y_.

