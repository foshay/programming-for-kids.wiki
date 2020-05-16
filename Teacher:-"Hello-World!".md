Welcome teacher, here is a short walk through on how to Create a "Hello World!" Lesson on the application.

To follow this walk through just must be logged in, if you have not logged in follow this link: ["Teacher Register/Log-in"](https://github.com/foshay/programming-for-kids/wiki/Teacher:-Register-Log-in-Walkthrough)

**Step 1:** In the teacher home screen pick New Lesson or from the Manage Lesson screen pick Create New Lesson.
![NewLesson1](https://user-images.githubusercontent.com/41708735/81875143-78751b00-9534-11ea-9afb-bf561393df13.PNG)
![NewLesson2](https://user-images.githubusercontent.com/41708735/81875144-790db180-9534-11ea-8e9d-c12c2239c500.PNG)

**Step 2:** You should have reached a screen as seen below. Fill out the "Lesson Name", "Question", "Hint" and "Answer" fields with any relevant information for the lesson.
![LessonBuild1](https://user-images.githubusercontent.com/41708735/81875276-c558f180-9534-11ea-8229-b03e810ce869.PNG)

**Step 3:** Adjusting the blockly component. This is the component that will grade the work of the student, depending on how you put the blockly component together. The blockly component at first, should look like below.
![blocklyTeach1](https://user-images.githubusercontent.com/41708735/81875659-a1e27680-9535-11ea-921c-3065c81320af.PNG)

**Hint1:** If you want to delete any unnecessary blocks, just drag an drop it in the trash can, which is in the right bottom of blockly.

![trashcan](https://user-images.githubusercontent.com/41708735/81879000-584a5980-953e-11ea-9568-e36aea3561b5.PNG)

**Hint 2:** If you want to minimize the blockly toolbar, click the blue button shown below.

![hidetoolbar](https://user-images.githubusercontent.com/41708735/81879293-33a2b180-953f-11ea-9c2a-5d41ed5a9733.PNG)

**Step 4:** To check if what the Student has created is correct, we want to use an if block from the "Logic" tab in the toolbar and place it in the grade block.

![blocklyTeach2](https://user-images.githubusercontent.com/41708735/81876547-d0615100-9537-11ea-9b4f-e6c49f0aaec1.PNG)

**Next** we want to set a condition, since we want to compare the user code with the answer. This is done by connecting a "=" (equal to symbol) to the if block, like below.

![blocklyTeach3_0](https://user-images.githubusercontent.com/41708735/81878786-e8d46a00-953d-11ea-99e6-2f6514b93e93.PNG)

**Next** we take the User Code block from the "User code" tab and place it in the "=" block, on the left side of the symbol. 

![blocklyTeach3](https://user-images.githubusercontent.com/41708735/81878785-e8d46a00-953d-11ea-97c4-ef905571b131.PNG)

**Next**, you want to set what you're comparing the user code to, which in this case we take from the "Text" tab and place it in the "=" block. Now type between the quotes the result you expect from your student, which in this case is "Hello World!".

![blocklyTeach4](https://user-images.githubusercontent.com/41708735/81878778-e7a33d00-953d-11ea-9002-acaa7ecd889c.PNG)

**In** the current situation the code of the student gets checked, but nothing will happen if it is true or false, so we need to put the "set result to 100" block in the slot next to do. Now when the student's code provides the correct answer, the student will get 100 points.

![blocklyTeach5](https://user-images.githubusercontent.com/41708735/81878781-e83bd380-953d-11ea-8a69-b8e4dc18216f.PNG)

**But**, if student's code is incorrect/false, nothing happens so we need to add an else statement, to tell the blocks what to do when the if condition is incorrect/false. This is done by clicking on the gear icon of the "if" block, once this is opened, drag for this situation the "else" block and put it under the if block, as shown below.

![blocklyTeach6](https://user-images.githubusercontent.com/41708735/81878782-e83bd380-953d-11ea-9293-eb0c39055a2d.PNG)

**Final**, now fill the else spot with a "set result to" block from the "Variables" Tab. Once that step is done get a number block from the "Math" tab and connect that to the "set result to" block, as seen below. 

![blocklyTeach7](https://user-images.githubusercontent.com/41708735/81878784-e83bd380-953d-11ea-8a8b-537a2a6c68cf.PNG)

**Small Summary** In the grade block, the **if** block compares the User code with the text block. If the condition is true, user code same as the text block, **do** will set the result to 100. If the condition is false, **else** will set the result to 0. The grade script will return the value that result holds , which will be the score the students gets for the lesson.

**Step 5:** If the blocks are all in the correct spot, the lesson must be saved. This is done by scrolling to the top of the page, and clicking the "Save" button.
![TeachSaveLesson1](https://user-images.githubusercontent.com/41708735/81879139-c131d180-953e-11ea-8f01-129132ba24eb.PNG)

**Next Walkthrough:** ["Teacher: Now you're using Blockly"](https://github.com/foshay/programming-for-kids/wiki/Teacher:-Now-you're-using-Blockly)

[Home](https://github.com/foshay/programming-for-kids/wiki)