•	**2 – Button:**
1.	Lets’ drag and drop our “UIDialogBox” prefab from our “Project” window to our “Hierarchy -> Canvas”. 
![](https://www.dropbox.com/s/osr2peff6t0j77i/Step%20-%201.png?dl=0)
2.	Let’s create “DialogBoxTest” script for testing purpose. After creating and writing down the following script, let’s create “DialogBoxTestObject” in our “Hierarchy -> Canvas” and add our script to the following object.
 
 
		
3.	Now, let’s create our 1st dialog box by setting the “Size” to “1” of “Dialog Box” under the “UIDialogBox” script. Now let’s fill the attribute of the dialog box using the following picture.
 

4.	Now, let’s create a “Purchase Box” in our canvas and add our “OnClick” target to our “UIDialogBox.CreatePresetDialogBox” and set the parameter to the name of our dialog box we want to call. As our sated dialog box name is “PREMIUM_2B_USER”, we are passing it as our parameter. Now let’s tap on the “Purchase Box” to create our first preset dialog box.
 



5.	Now, if we click on the “Yes” button, you can see at the console that “Purchase Successful” has shown and the dialog box got closed automatically.
 

•	**3 – Button:** There are only few difference between these 2 types, so I am going to show where the difference is going to be.
1.	Let’s create another preset dialog box with 3 – button.
 
2.	Now if you follow the previous step from “2-4” from creating “2 – Button Dialog Box”. You will find the output like this.
 
