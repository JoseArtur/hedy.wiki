_Sidenote: Hedy does not contain a requirements document accessible to the public. As such, all we present in the requirements section of our issue descriptions comes from our perspective on the code presented to us, not from official Hedy documents._

# Issue #5000 - Skip front-end warning for music
### Issue
In the Hedy frontend, whenever a piece of code does not contain a print statement, a warning is shown.

![warning shown when print statement absent](https://github.com/JoseArtur/hedy/blob/main/wiki_images/s9.png)

Because almost all outputs in Hedy are done through print statements, this warning becomes very valuable to students who might have simply forgotten to include the print statement and would otherwise become puzzled at why the program isn't outputting anything.

There are however, two types of outputs in Hedy that do not require a print statement. Therefore, for adventures that deal with these special output types, no print statement is required for the code to be correct and therefore no warning should be issued upon the absence of a print statement.

The first of these special output types is the turtle, a small turtle-looking entity that draws simple images on the screen and can be controlled by the user using the forward and turn statements. For adventures including the turtle, an exception has already been added in the code that prevents a no print statement warning from being shown.

![warning not shown with turtle-type output](https://github.com/JoseArtur/hedy/blob/main/wiki_images/s10.png)

The second is music, a type of audio output that is triggered by the play statement, which causes Hedy to play a musical note for the student. For adventures including music-type outputs, no exception has been added, therefore causing a bug whereby a warning is shown whenever the print statement is absent in spite of the code being correct. This is what we wish to correct.

![warning shown with music-type output](https://github.com/JoseArtur/hedy/blob/main/wiki_images/s11.png)

### Requirements
We can easily see how this bug might have been overlooked by considering that when Hedy started, the only output type was the print statement. With that in mind we can create the following user story, that in a pre-turtle-type and pre-music-type output world would hold true:
> "As a student, I want to receive a warning in case I forgot to enter a print statement so that I can immediately grasp my mistake and quickly correct the problem"

With the addition of special output types, the user story stops being universal. To correct this, we suggest modifying the previous user story to this:
> "As a student, I want to receive a warning in case I forgot to enter a print statement on an adventure where the only type of output present is print statements so that I can immediately grasp my mistake and quickly correct the problem"

This new user story is valid not only for music-type but also turtle-type outputs.

### Source code files
To fix this issue we modified the following source code file:
* **static/js/app.ts** - The main file responsible for front end code

### Design of the fix
This issue arose because of the checks made before issuing a missing print statement warning in the function runPythonProgram, that is run after the user clicks the Run code button.

The previous code would check if there was any output from print statements and also if the adventure contained a turtle. It would however neglect to check whether the adventure contained any music.

![Previous code](https://github.com/JoseArtur/hedy/assets/75997357/501486ec-3056-4b1b-acc3-b0d078af0907)

### Fix source code
To fix the bug we added a simple check to see if the adventure included any music, in which case no warning would be shown.

![Fixed code](https://github.com/JoseArtur/hedy/assets/75997357/ff618476-742f-4f85-a524-2daac371f3a8)

All tests were successful and missing print statement warnings were no longer shown on music adventures, instead being replaced by the expected success message.

![No more missing print statement warnings shown](https://github.com/JoseArtur/hedy/assets/75997357/63270a0d-b847-4793-82cf-4ac34d847716)

### Submit the fix
Our pull request to the Hedy project that addresses issue #5000 may be viewed [here](https://github.com/hedyorg/hedy/pull/5488)