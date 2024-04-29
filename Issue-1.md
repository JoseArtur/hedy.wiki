_Sidenote: Hedy does not contain a requirements document accessible to the public. As such, all we present in the requirements section of our issue descriptions comes from our perspective on the code presented to us, not from official Hedy documents._

# Issue #5408 - Variable list appearing automatically
### Issue
At present, when a piece of user code is run, a list containing all variables in the code with their respective values is shown in a small pop-up in the upper right corner of the code screen, as shown below. The pop-up grows vertically in size as the number of variables increases. This creates a bug in any program with a sufficiently large number of variables, as beyond a certain size the lower part of the pop-up becomes obstructed by the rim of the code screen making it so we can’t see some of the variables.

### Requirements
A user story that clearly identifies the current bug as a problem may be expressed thusly:
> “As a student, I want to see all variables in my code in a concise list in order to find bugs more easily”

The following images show an example of when the current approach satisfies and fails to satisfy the user story respectively.

![satisfies user story](https://github.com/JoseArtur/hedy/blob/main/wiki_images/s1.png)
![fails to satisfy user story](https://github.com/JoseArtur/hedy/blob/main/wiki_images/s2.png)

### Source code files
TODO

### Design of the fix
Our solution follows a similar sequence diagram to the original.

![original sequence diagram](https://github.com/JoseArtur/hedy/blob/main/wiki_images/s3.png)

Adding to it some complexity related to showing and hiding the variables.

![sequence diagram of our solution](https://github.com/JoseArtur/hedy/blob/main/wiki_images/s4.png)

The final result transforms the small variables pop up in the upper right corner into a larger tab in the bottom of the code screen. This tab can be expanded by clicking the arrow above the tab. It can also be hidden completely by clicking the toggle show variables button below the code screen, as can be demonstrated by the below video.

https://github.com/JoseArtur/hedy/assets/75997357/d582f964-6757-49e1-b908-b04856a625b6

### Fix source code
This was achieved by TODO

### Submit the fix
Our pull request to the Hedy project that addresses issue #5408 may be viewed here
