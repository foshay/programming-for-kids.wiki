Welcome teacher, here is a short walk through on how to Create a "Now you're using blockly" Lesson on the application. For this lesson we check if the students did their Quicksort algorithm correct.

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

**step 4:** First we want to a variable that is either True or False. Create this variable by clicking on the "Variables" tab, and call it for example "flag". Set the "flag" variable as true by attaching "true" block from the "Logic" tab. Now put it in the "grade" block, and for ease take the "set result to 100" block outside the "grade" block. Your blocks should look like below.

![TeachStep4](https://user-images.githubusercontent.com/41708735/82108465-d53c2580-972e-11ea-8e24-35ffb0b11963.PNG)

**step 5:** Now we create a variable called for example "StudentAnswer" and set it to what the UserCode contains. This is done in the same type of way as step 4. Your blocks should look like below.

![TeachStep5](https://user-images.githubusercontent.com/41708735/82108990-35cd6180-9733-11ea-923a-d5672b889b9c.PNG)

**step 6:** The flag block will be used for the "for" loop we create next. The for loop will check if the provided answer of the student is correct. The students answer is a list of values, which should be in ascending order. To check if the order is incorrect, we check if the current value is higher than the next value in the list. Lets start by attaching a "for" loop from the "Loops" tab under the flag. We want to be sure that we don't loop too much or too far. So we set that we loop from 1 to "length of 'StudentAnswer' - 1" by 1. We do this with "length of" block from the "Lists" tab, the "'' - ''" block from the "Math" tab, and a "StudentAnswer" block. Your blocks should look like below.

![TeachStep6](https://user-images.githubusercontent.com/41708735/82108991-3665f800-9733-11ea-8594-2029d4edf3a7.PNG)

**Step 7:** Now within the for loop, we put an "if" block with a condition to check if the order is incorrect. We check if the value of "StudentAnswer" at position i is bigger than the value of "StudentAnswer" at position i + 1. If the condition is correct we change or flag to false, which means that the answer the student provided was incorrect. If the the condition is incorrect, nothing happens, which will mean the flag will not change. If the flag never changes to false, thus stay true, the students answer was correct. So connect to the "do" slot a "set flag to" block that is connected to a "false" block. Your blocks should look like below.

![TeachStep7](https://user-images.githubusercontent.com/41708735/82109140-17b43100-9734-11ea-9d05-6a441e8e0635.PNG)

**Step 8:** Now we need one more "if" block, that checks what flag is. We want to set it to "if flag = true", do "set return to 100" (the block we took out in step 4), else "set return to 0". The "else" can be added by clicking on the "gear" icon of the "if" block, then drag and drop the else to the right. Your blocks should look like below.

![TeachStep8](https://user-images.githubusercontent.com/41708735/82109301-17686580-9735-11ea-8cef-1eff35ecacae.PNG)

[Home](https://github.com/foshay/programming-for-kids/wiki)