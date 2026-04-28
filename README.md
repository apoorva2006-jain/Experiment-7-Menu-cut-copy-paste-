# Experiment-7-Menu-cut-copy-paste-

Aim

To create an Android app that demonstrates text editing functionalities using an options menu including Cut, Copy, Paste, Delete, Select All, and Unselect All.

Algorithm
1. Launch Android Studio and create a new Android application.
2. Create the user interface with an EditText inside a LinearLayout.
3. Create a menu XML file and define required menu options.
4. Link the menu file to the activity using getMenuInflater() method.
5. Declare and initialize the EditText variable in MainActivity.
6. Create a string variable to act as temporary storage for text operations.
7. Override onOptionsItemSelected() to detect selected menu items.\
8. Perform Cut operation by saving text and clearing the input field.
9. Perform Copy operation by saving text only.
10. Perform Paste operation by inserting stored text into EditText.
11. Perform Delete operation by removing all text.
12. Perform Select All using built-in EditText selection method.
13. Perform Unselect All by removing text selection.
14. Show appropriate messages using Toast for user interaction.
15. Execute the app and check functionality of each menu option.
