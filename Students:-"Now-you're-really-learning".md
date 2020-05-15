Welcome student, here is a short walk through on how to complete the "Hello World!" lesson on the application.

To follow this walk through just must be logged in, if you have not logged in follow this link: ["Student: Register/Log-In"](https://github.com/foshay/programming-for-kids/wiki/Students:-Register-Log-in-walkthrough)

This walk through is more advanced, if you haven't done the "Hello World!" walk through first: ["Student: Hello World!"](https://github.com/foshay/programming-for-kids/wiki/Students:-%22Hello-World!%22-walkthrough)

**Step 1:** The goal of this lesson is to create a list, which has numbers in random order, and order these numbers in ascending order. Let's start by creating a variable that will hold the list of numbers. Open the "Variables" tab and create a variable named for example "Numbers". Now add the "set Numbers to" block in your "usercode" block. **Next** add a in "create list with" block, from the "Lists" tab and connect it to the "Numbers" block. **Final fill the list block with values, which can be found in the "Math" tab. The result should be like below.

![StudStep1](https://user-images.githubusercontent.com/41708735/82102344-92b72080-970f-11ea-8093-144a13249e0e.PNG)

**Step 1-Extra:** If you want to add more values to the list click on the gear icon, and drag and drop more "item" blocks in, as seen below, and then fill it with a value.

![StudStep1Extra](https://user-images.githubusercontent.com/41708735/82102538-2ee12780-9710-11ea-8c95-559e94ea0219.PNG)

**Step 2:** Creating the quicksort function, which is done by clicking the "Functions" tab, and clicking on the block that says do something, but without retun. Now just drop the block anywhere, and rename the block by clicking on "do something", and lets name it "quicksort". This will be the function that implements the Quicksort algorithm. 

![StudStep2](https://user-images.githubusercontent.com/41708735/82102832-14f41480-9711-11ea-8100-f85b80ae48f4.PNG)

**Step 3:** Next up, we will implement which variables the Quicksort function expects, so the function can work with it within the function. Click on the gear icon of the "quicksort" block, Then drag and drop in 3 "input name blocks, and name them array, low and high, as seen below.

![StudStep3](https://user-images.githubusercontent.com/41708735/82103035-d3b03480-9711-11ea-9279-0dd4afa73862.PNG)

**Step 4:** Now lets call the Quicksort function, by going to the "Functions" tab and picking the "quicksort" block. Attach the block in the "usercode" block, under the "set Number to" block. As can be seen the "quicksort" block has 3 open slots, array, low and high, which need to filled. The array slot should be filled with the created list: "Numbers", as seen below.

![StudStep4](https://user-images.githubusercontent.com/41708735/82103466-669d9e80-9713-11ea-905b-1e61b769113e.PNG)

**Step 5:** Low and high still need to filled, but it is important to have the correct values. Low should hold the position value of the first number in the "Numbers" list, which in this case is 1. To clear up any confusion, the value at position 1 of the "Numbers" list is 6, position 2 holds value 3, etc. To implement this, we fill the low slot with the starting index, which in this case is the value 1, from the "Math" tab. High should be the ending index, which can be found by checking the size of the "Numbers" list. The list at this moment contains 4 elements, and starts at index 1, which means the ending index is 4. But there could be case where you don't know how many elements the list contains, so it is best practice to use the "length of" block, which can be found in the "Lists" tab. Connect the block to the "high" slot, and attach the "Numbers" list to it. Your result should look like below.

![StudStep5](https://user-images.githubusercontent.com/41708735/82103772-a0bb7000-9714-11ea-84e0-4d3e609f1eef.PNG)

**Step 6:** We swap back to the Quicksort function, to put in blocks to tell it what it needs to do. We will put in an "if" block from the "logic" tab. We set the condition to check if low is smaller than high (low < high). To implement this, check the "Math" and "Variables" tabs for the needed blocks. If the condition correct we set a variable, which we now create, to a value gained from a function we will create in the next step. Your results should look as below.

![StudStep6](https://user-images.githubusercontent.com/41708735/82104137-f3495c00-9715-11ea-90a5-1695522dd206.PNG)
