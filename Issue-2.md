_Sidenote: Hedy does not contain a requirements document accessible to the public. As such, all we present in the requirements section of our issue descriptions comes from our perspective on the code presented to us, not from official Hedy documents._

# Issue #5089 - Variable is not highlighted if followed by an exclamation mark
### Issue
In Hedy when a variable name is declared, any string that is not a reserved word and contains the variable name is interpreted as containing the variable itself. Imagine therefore, the following series of statements:

```
name is Hedy
print name!
```

According to Hedy logic, the name in the second statement should be interpreted as the variable name, and the console should therefore read "Hedy" after execution of the code.

Indeed, the compiler subscribes to that logic and the result of the print statement is exactly what we would expect. However, upon careful observation, we can identify a bug not in the compiler, but in the highlighter.

The highlighter, in this case, goes again Hedy logic and is unable to identify the name in the second statement as the variable name, instead, influenced by the exclamation mark, it identifies the unit name! as if it was a string, when both Hedy logic and the compiler say otherwise.

![name! not highlighted correctly](https://github.com/JoseArtur/hedy/blob/main/wiki_images/s8.png)

### Requirements
The current bug can be interpreted as going against the following user story, created by us, that illustrates a paradigm of Hedy highlighter logic:
> “As a student, I want to see all variables in my code highlighted in order to trace flows of data back to their origins in the code”

In the following image we can see how the example given in the previous section of this document would look if it respected the above user story.

![name! highlighted correctly](https://github.com/JoseArtur/hedy/assets/65734671/a6043030-8327-43e6-8357-4c9445b437a8)
### Source code files
The source code file modified to fix this issue was:
* **highlighting/lezer-grammars/level2.grammar** - Grammar used by SyntaxTree for the highlighter

### Design of the fix
The issue was related to the syntax highlighter not correctly recognizing and highlighting a variable name when it was followed by a special character. This was due to the way the Text token was defined in the grammar file.

In the previous code, the Text token was defined as any sequence of characters that are not newline (\n), space ( ), or hash (#). This meant that special characters like !, ?, and . were considered part of the Text token, causing the syntax highlighter to not recognize them as separate entities.

![Previous code](https://github.com/JoseArtur/hedy/assets/65734671/c23d85cb-d80e-4e8e-84b6-e6a87c7f17d9)


### Fix the code
To fix the bug, we introduced a new SpecialChar token to the grammar file. This token represents the exclamation mark (!), question mark (?), and period (.) characters.

By modifying the highlighter code to support the SpecialChar, the syntax highlighter can now recognize and highlight the variable name even when a special character follows it.

![Our fixed code](https://github.com/JoseArtur/hedy/assets/65734671/80d4bfd0-38ed-492a-b461-b9cde78e47b3)

### Submit the fix

Our pull request to the Hedy project that addresses issue #5089 may be viewed [here](https://github.com/hedyorg/hedy/pull/5480)