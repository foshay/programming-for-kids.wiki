Welcome teacher, here is a short walk through on how to Create a "Hello World!" Lesson on the application.

**Step 1:** In the teacher home screen pick New Lesson or from the Manage Lesson screen pick Create New Lesson.
![NewLesson1](https://user-images.githubusercontent.com/41708735/81875143-78751b00-9534-11ea-9afb-bf561393df13.PNG)
![NewLesson2](https://user-images.githubusercontent.com/41708735/81875144-790db180-9534-11ea-8e9d-c12c2239c500.PNG)

**Step 2:** You should have reached a screen as seen below. Fill out the "Lesson Name", "Question", "Hint" and "Answer" fields with any relevant information for the lesson.
![LessonBuild1](https://user-images.githubusercontent.com/41708735/81875276-c558f180-9534-11ea-8229-b03e810ce869.PNG)

**Step 3:** Adjusting the blockly component. This is the component that will grade the work of the student, depending on how you put the blockly component together. The blockly component at first, should look like below.
![blocklyTeach1](https://user-images.githubusercontent.com/41708735/81875659-a1e27680-9535-11ea-921c-3065c81320af.PNG)

**Step 4:** To check if what the Student has created is correct, we want to use an if block from the "Logic" tab in the toolbar and place it in the grade block.

![blocklyTeach2](https://user-images.githubusercontent.com/41708735/81876547-d0615100-9537-11ea-9b4f-e6c49f0aaec1.PNG)

**Next** we take the User Code block from the "User code" tab and connect it to the if block. 

![blocklyTeach3](https://user-images.githubusercontent.com/41708735/81876548-d0f9e780-9537-11ea-9979-cc9d5d52bb21.PNG)

**Next**, you want to set the condition, which in this case we take from the "Text" tab and connect it with the User code block. Now type between the quotes the result you expect from your student, which in this case is "Hello World!".

![blocklyTeach4](https://user-images.githubusercontent.com/41708735/81876549-d0f9e780-9537-11ea-8516-b878e2a4b376.PNG)

**In** the current situation the code of the student gets checked, but nothing will happen if it is true or false, so we need to put the "set result to 100" block in the slot next to do. TNow when the student's code provides the correct answer, the student will get 100 points.

![blocklyTeach5](https://user-images.githubusercontent.com/41708735/81876550-d0f9e780-9537-11ea-9e13-6c273f9e745f.PNG)

**But**, if student's code is incorrect/false, nothing happens so we need to add an else statement, to tell the blocks what to do when the if condition is incorrect/false. This is done by clicking on the gear icon of the "if" block, once this is opened, drag for this situation the "else" block and put it under the if block, as shown below.

![blocklyTeach6](https://user-images.githubusercontent.com/41708735/81877055-fd623380-9538-11ea-990f-929b1b1b5903.PNG)

**Final**, now fill the else spot with a "set result to" block from the "Variables" Tab. Once that step is done get a number block from the "Math" tab and connect that to the "set result to" block, as seen below. 

![blocklyTeach7](https://user-images.githubusercontent.com/41708735/81877399-cc363300-9539-11ea-9fbf-74e0c652540e.PNG)

**Small Summary** In the grade block, the if block compares the User code with the text block. If the condition is true, user code same as the text block, **do** will set the result to 100. If the condition is false, **else** will set the result to 0. The grade script will return the value that result holds , which will be the score the students gets for the lesson.

**Step 5:** If the blocks are all in the correct spot, the lesson must be saved. This is done by scrolling to the top of the page, and clicking the "Save" button.
![TeachSaveLesson1](https://user-images.githubusercontent.com/41708735/81877921-5632cb80-953b-11ea-8408-e15eaaeacf0a.PNG)




