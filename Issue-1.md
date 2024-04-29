_Sidenote: Hedy does not contain a requirements document accessible to the public. As such, all we present in the requirements section of our issue descriptions comes from our perspective on the code presented to us, not from official Hedy documents._

# Issue #5408 - Variable list appearing automatically
### Issue
Currently, whenever user code is executed, a list containing all variables within the code along with their respective values is displayed in a small pop-up in the upper right corner of the code screen, as depicted below. This pop-up persists throughout the code execution. The objective of this issue is to have the variables appear only when the user runs the code using the "debugger mode" for a few seconds and then disappear afterward. Should the user require the variable list again, they can press the "tag" button to open the variables list.
As the number of variables increases, the size of the pop-up grows vertically. This presents a bug in programs with a sufficiently large number of variables, as beyond a certain size, the lower portion of the pop-up becomes obscured by the edge of the code screen, resulting in some variables being hidden.



### Requirements
A user story that clearly identifies the current bug as a problem may be expressed thusly:

> “As a user, I want the variable list to appear only when running the code in "debugger mode" for a few seconds, and then disappear afterward. If I need to reference the variable list again, I should be able to do so by clicking a designated button. This will prevent the variable list from cluttering my workspace during regular code execution.”

The first GIF illustrates the current behavior where the variables are automatically displayed after running the code.

![Current behavior](https://github.com/JoseArtur/hedy/assets/101637594/a5a40792-a78f-47f6-8920-8ec055bc0f1d)


The following images show an example of when the current approach satisfies and fails to satisfy the user story respectively.

![satisfies user story](https://github.com/JoseArtur/hedy/blob/main/wiki_images/s1.png)
![fails to satisfy user story](https://github.com/JoseArtur/hedy/blob/main/wiki_images/s2.png)

### Source code files

The source code file modified to fix this issue ware:


* static/js/app.ts - TypeScript file responsible for changing the app's behavior.
* static/js/debugging.ts - TypeScript file responsible for changing the debugger's behavior.
* template/incl/editor-and-output.html - HTML page used for adding function calls and making some UI adjustments.

### Design of the fix
Our solution follows a similar sequence diagram to the original.

![original sequence diagram](https://github.com/JoseArtur/hedy/blob/main/wiki_images/s3.png)

Adding to it some complexity related to showing and hiding the variables.

![sequence diagram of our solution](https://github.com/JoseArtur/hedy/blob/main/wiki_images/s4.png)

The final result transforms the small variables pop up in the upper right corner into a larger tab in the bottom of the code screen. This tab can be expanded by clicking the arrow above the tab. It can also be hidden completely by clicking the toggle show variables button below the code screen, as can be demonstrated by the below gif.

![ezgif-5-a3932576ec](https://github.com/JoseArtur/hedy/assets/101637594/8b8a839b-30fd-4508-beec-5c7005774b45)

After implementing the desired change, as shown in the second GIF, the variable list will only appear when entering "debugger mode" and for a limited time.
 
![Variable List after change](https://github.com/JoseArtur/hedy/assets/101637594/ddb29100-7748-4e99-95a6-c4d01242215f)

### Fix source code

To fix the code, we created two functions for expanding (expandVariableView() in app.ts) and reducing the variable list (closeVariableView() in app.ts). These functions were implemented to address the overflow issue caused by a lengthy variable list.

Additionally, we modified the runit() function to include flags 'debug' and 'continue', ensuring that the variable list automatically appears in debug mode and disappears after a 5-second timeout.

The 'editor-and-output.html' underwent some UI adaptations, and we added onClick events to call the expandVariableView() and closeVariableView() functions mentioned earlier.

### Submit the fix

Our pull request to the Hedy project that addresses issue #5408 may be viewed [here](https://github.com/hedyorg/hedy/pull/5481)


