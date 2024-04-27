_Sidenote: Hedy does not contain a requirements document accessible to the public. As such, all we present in the requirements section of our issue descriptions comes from our perspective on the code presented to us, not from official Hedy documents._

# Issue #5089 - Variable is not highlighted if followed by an exclamation mark
### Issue
In Hedy when a variable name is declared, any string that is not a reserved word and contains the variable name is interpreted as containing the variable itself. Imagine therefore, the following series of statements:

```
name is Hedy
print name!
```

According to Hedy logic, the name in the second statement should be interpreted as the variable name, and the console should therefore read "Hedy" after execution of the code

Indeed, the compiler subscribes to that logic and the result of the print statement is exactly what we would expect. However, upon careful observation, we can identify a bug not in the compiler, but in the highlighter.

The highlighter, in this case, goes again Hedy logic and is unable to identify the name in the second statement as the variable name, instead, influenced by the exclamation mark, it identifies the unit name! as if it was a string, when both Hedy logic and the compiler say otherwise.

![name! not highlighted correctly](https://github.com/JoseArtur/hedy/blob/main/wiki_images/s8.png)

### Requirements
The current bug can be interpreted as going against the following user story, created by us, that illustrates a paradigm of Hedy highlighter logic:
“As a student, I want to see all variables in my code highlighted in order to trace flows of data back to their origins in the code”

In the following image we can see how the example given in the previous section of this document would look if it respected the above user story

![satisfies user story](https://github.com/JoseArtur/hedy/blob/main/wiki_images/s9.png)

### Source code files
TODO - Identify all files relevant to the problem

### Design of the fix
TODO - Show how the highlighter flow has been changed by our fix (preferably with a UML diagram)

### Fix the code
TODO - Explain our code