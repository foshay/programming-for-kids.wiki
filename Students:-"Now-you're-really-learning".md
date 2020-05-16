Welcome student. This is a short walk through on how to complete the "Now you're really learning" lesson on the application. We will implement the Quicksort algorithm.

To follow this walk through you must be logged in. If you have not logged in before, follow this link: ["Student: Register/Log-In"](https://github.com/foshay/programming-for-kids/wiki/Students:-Register-Log-in-walkthrough)

This walk through is more advanced, if you haven't done the "Hello World!" walk through first: ["Student: Hello World!"](https://github.com/foshay/programming-for-kids/wiki/Students:-%22Hello-World!%22-walkthrough)

**Step 1:** The goal of this lesson is to create a list, which contains numbers in a random order, and sort these numbers in ascending order. Let's start by creating a variable that will hold the list of numbers. Open the "Variables" tab and create a variable named, for example, "Numbers". Now add the "set Numbers to" block in your "usercode" block. **Next** add a "create list with" block, from the "Lists" tab and connect it to the "Numbers" block. **Finally fill the list block with values, which can be found in the "Math" tab. The result should look like the image below.

![StudStep1](https://user-images.githubusercontent.com/41708735/82102344-92b72080-970f-11ea-8093-144a13249e0e.PNG)

**Step 1-Extra:** If you want to add more values to the list, click on the gear icon and drag and drop more "item" blocks in, as seen below, and then fill it with a value.

![StudStep1Extra](https://user-images.githubusercontent.com/41708735/82102538-2ee12780-9710-11ea-8c95-559e94ea0219.PNG)

**Step 2:** Create the quicksort function, which is done by clicking the "Functions" tab, and clicking on the block that says do something, but without a return. Now, just drop the block anywhere and rename the block by clicking on "do something". Let's name it "quicksort". This will be the function that implements the Quicksort algorithm. 

![StudStep2](https://user-images.githubusercontent.com/41708735/82102832-14f41480-9711-11ea-8100-f85b80ae48f4.PNG)

**Step 3:** Next, we will implement which variables the Quicksort function expects, so the function can work with it within the function. Click on the gear icon of the "quicksort" block, then drag and drop in 3 "input name blocks and name them array, low, and high. Your result should look like the image below.

![StudStep3](https://user-images.githubusercontent.com/41708735/82103035-d3b03480-9711-11ea-9279-0dd4afa73862.PNG)

**Step 4:** Now, let's call the Quicksort function by going to the "Functions" tab and picking the "quicksort" block. Attach the block in the "usercode" block under the "set Number to" block. As can be seen, the "quicksort" block has 3 open slots which need to be filled: array, low and high. The array slot should be filled with the created list: "Numbers". Your result should look like the image below.

![StudStep4](https://user-images.githubusercontent.com/41708735/82103466-669d9e80-9713-11ea-905b-1e61b769113e.PNG)

**Step 5:** Low and high still need to filled, but it is important to have the correct values. Low should hold the position value of the first number in the "Numbers" list, which in this case is 1. To clear up any confusion, the value at position 1 of the "Numbers" list is 6, position 2 holds value 3, etc. To implement this we fill the low slot with the starting index, which in this case is the value 1, from the "Math" tab. High should be the ending index, which can be found by checking the size of the "Numbers" list. The list now contains 4 elements and starts at index 1, which means the ending index is 4. But there could be cases where you don't know how many elements the list contains, so it is best practice to use the "length of" block, which can be found in the "Lists" tab. Connect the block to the "high" slot and attach the "Numbers" list to it. Your result should look like the image below.

![StudStep5](https://user-images.githubusercontent.com/41708735/82103772-a0bb7000-9714-11ea-84e0-4d3e609f1eef.PNG)

**Step 6:** Now we look back to the Quicksort function, to put in blocks to tell it what it needs to do. We put in an "if" block from the "logic" tab. We set the condition to check if low is smaller than high (low < high). To implement this, check the "Math" and "Variables" tabs for the required blocks. If the condition is correct we set a variable, which we now create, to a value gained from a function we will create in the next step. Your results should look like the image below.

![StudStep6](https://user-images.githubusercontent.com/41708735/82104137-f3495c00-9715-11ea-90a5-1695522dd206.PNG)

**Step 7:** Create a second function, this time with return, and name it "partition". This function will take the last element (high) as a pivot. The pivot will be placed in the correct spot in the list and will move all the smaller values to the left of the pivot, and the bigger values right of the pivot. The "partition" function will also need to work with "array", "low" and "high", so add these in by clicking on the gear icon of the function. Your result should look like the image below.

![StudStep7](https://user-images.githubusercontent.com/41708735/82104692-212fa000-9718-11ea-9a2b-7d7009afe533.PNG)

**Step 8:** Now we implement the partition function, so all created blocks go in the "partition" block. Create a variable i and set to low - 1 (i = low - 1) , this is the index of the smaller element. Now, create the variable pivot and set it to the value that is at position "high" of the array. This is done by "set pivot to" block attached to the "in list array get # high" block, which can be found in "Variables" and "Lists" tabs. Your result should look like the image below.

![StudStep8](https://user-images.githubusercontent.com/41708735/82105120-edee1080-9719-11ea-8457-4f6683bb1eea.PNG)

**Step 9:** Next, we make a for loop which starts at index "low" and finishes when it reaches index "high - 1". This block can be found in the "Loops" tab. Connect it under the "pivot" block. The for loop block should look like: "count with 'j' from 'low' to 'high - 1' by 1". In this for loop we will check the condition if the value in the "array" at position 'j' is smaller than the value of "pivot" (if array[j] < pivot). This is done so we can start swapping values. To get this condition in your if statement, you need to use the "compare" block from the "Logic" tab and fill the left part with the "in list 'array' get # 'j'" from the "Lists" tab. The right part needs the variable pivot. Your result should look like the image below.

![StudStep9](https://user-images.githubusercontent.com/41708735/82105490-d152d800-971b-11ea-8349-e63172ee4e2b.PNG)

**Step 10:** When the if condition is met we want to start swapping values around in "array". First we increment the index of smaller element, which means we do i + 1. In this case we do this by using the "change 'i' by 1" block. _Next we start swapping the found values to the left of the pivot. This is done by creating a temporary variable that we fill with the value from "array" at positon "i". Now we replace the value from "array" at positon "i", with the value from "array" at positon "j". Last we replace the value from "array" at positon "j" with the value from the temporary variable which actually was the original value from "array" at positon "i" before it got changed._ Create a variable block called "temp" and set it to "in list 'array' get # 'i'" block.
Now get a "in list array set # 'i' as ''" block, and fill the last part with the value of "array" list at position j. Finally, set the value of "array" list at position j as the value of the "temp" variable. Your result should look like the image below.

![StudStep10](https://user-images.githubusercontent.com/41708735/82106027-d9f8dd80-971e-11ea-8c9b-837a5682dcc3.PNG)

**Step 11:** The for loop is done, but the partition function is not. We should swap the ending index with the current index of smaller element plus 1. This puts the pivot in the correct spot of the array. This is done in the exact same way as the swapping in step 9. This is why some coders will make it a function, so they can just call the function, instead of retyping the same code. The blocks needed, is a temporary variable with the value of array[i + 1], then we set the array[i + 1] value as array[high], finally we set the array[high] as the value of the temporary variable. Your result should look like the image below.

![StudStep11](https://user-images.githubusercontent.com/41708735/82106395-ed0cad00-9720-11ea-8420-09c2b4259bee.PNG)

**Step 11:** To finish the partition function we want to tell at which index we have put the pivot. So at the bottom of the function we return that position, which is i + 1. Attach the "i + 1" block to the return slot. This function should now put all low values left of the pivot and high values right of the pivot. Your result should look like the image below.

![StudStep12](https://user-images.githubusercontent.com/41708735/82106468-77eda780-9721-11ea-9aa3-68f68fd8634f.PNG)

**Step 13:** We are getting close to the end. Next we have to finish up the Quicksort function. Lets set the pi variable with the partition function, from the "Functions" tab. Fill the slot array with "array", low with "low" and high with "high", so that the list and indexes are passed to the function. Your result should look like the image below.

![StudStep13](https://user-images.githubusercontent.com/41708735/82106556-24c82480-9722-11ea-88a4-e5eb06c0aa94.PNG)

**Step 14:** Now comes the real magic of the Quicksort algorithm. _We call the function within itself, but the values we pass in the function split the list in half. We will have the left side of the current pivot, and right side of the current pivot. Now for explanation we take the left side, which goes through the Quicksort function, which means it will go through the partition function, which creates another pivot and puts smaller values left of the pivot, and bigger values right of the pivot. This process keeps happening until the if statement in the Quicksort function is false, which by then should mean that all values have been swapped around to be in the correct order._ This is implemented quite easy, within the "if" block we call the Quicksort function, with the block from the "Functions" tab, we do this twice (left and right side). The first function we fill the array slot with "array", the low slot with "low" and the high slot with "pi - 1". The second function we also fill the array slot with "array", the low slot with "pi + 1" and the high slot with "high". Your result should look like the image below.

![StudStep14](https://user-images.githubusercontent.com/41708735/82106968-90ab8c80-9724-11ea-9d3a-a57be96648c4.PNG)

**Step 15:** There is only one step left, which is turn in your result. In your "usercode" block at return attach a "Numbers" list block, which should now contain an ordered list of values. Your result should look like the image below.

![StudStep15](https://user-images.githubusercontent.com/41708735/82107035-ff88e580-9724-11ea-9951-832865068f56.PNG)

**All blocks together:**

![StudStepFinal](https://user-images.githubusercontent.com/41708735/82107098-6c9c7b00-9725-11ea-8d3c-0a0c5e27b6d9.PNG)

[Home](https://github.com/foshay/programming-for-kids/wiki)