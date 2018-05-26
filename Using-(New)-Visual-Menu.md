Geeks might be pretty wondering: how to use this program to present a visual menu before you...

All confusions regarding how to use this menu will be sorted out here...

Please follow the guide step-wise

# Step 1:
### Include the .cpp file!

You must be using this menu in your programs, so make sure that you put the menu_creator.cpp in your working directory.

Then you can just use the following statement

````c++
#include "menu_creator.cpp"
````

If you intend to use this file from a static location or from a variable directory(within your working directory), then do include that path, so that your program can use the code within menu_creator.cpp

# Step 2:
### Verify menu_creator.cpp file once again!

Open the menu_creator.cpp file in your editor and verify that the main() function in menu_creator.cpp is either deleted or commented out. If not, then the main() function would conflict with the main() function in your program and ultimately return an error

**Warning: The main function in menu_creator.cpp was intended for representative purposes, so you don't need that part of the code in your program!**

# Step 3:
### Identify your menu location!
A crucial step. You have to identify the location at which your menu should be printed.

*Think of the console window as a graph paper.

Follow the diagram given in the menu_creator.cpp(also presented below:)
````c++
/*	NOTE: x and y position elements are based on the coordinate system
		It looks like as if the whole program is in the 4th quadrant
		(0,0)	x(1)	x(2)	x(3)	.	.	.
		y(1)
		y(2)
		y(3)
		.
		.
		.
	*/
````
Every program in C++ actually executes in the fouth quadrant of the coodinate system(Note, but the ordinate is always taken as positive). The horizontal is the x axis and the vertical is the y axis, as you can see in the above diagram. The first point of the program(where the program execution starts is (0,0), which is the top-left corner.

Look into the following diagram for more information
![The Axes ](https://user-images.githubusercontent.com/34955854/40572437-ffceb30a-60c9-11e8-8d6f-6653e0c9c969.png)

Hence, if you want to view your menu on a position 5 on the X-axis and 3 on the Y-Axis, then your coordinates are (5,3)

*Note: The first line in the X-axis and Y-Axis is each noted as zero i.e, the abscissa = 0 and the ordinate = 0, respectively. Thus, a position of (5,0) means that it's on the X-Axis(Horizontally, the first line) and (0,3) means that it's on the Y-Axis(vertically, the first line).

# Step 4:
### Declare the starting position!

Declare an object of structure position, and initialize it with the abscissa and ordinate that you decided on the previous step. Let the object be named as str.
````c++
position str;
````
Now initializing the position as (0,0) (You may use any other location). Here str.x = 0(abscissa) and str.y = 0(ordinate)
````c++
str.x=0; //abscissa
str.y=0; //ordinate
````

# Step 5:
### Declare the other arguments!

Declare the number of items in your menu. For example, if your menu has 7 items then declare as
````c++
int no_items=7;
````
Now declare the name of each item. This data is taken as an array of string. Look into the following example.
````c++
char menu_items[no_items][260]={"Apples","Bananas","Grapes","Guava","Potato","Tomato","Ginger"};
````

Look on the above code carefully. Use the number of rows in the array same as the number of menu items. Though the length of the string is capped at 260 characters, so many of the menu item names must not exceed 260 characters

**Warning: If the names of menu items declared are more or less than the number of items declared before or if their lengths are more than 260 characters, then potential data loss or inclusion of junk value can occur.**

Now declare another variable which would store the menu id returned after the function is successfully executed. You can later use this menu id to run various other functions or parts of the code, as a part of your menu-driven program.
````c++
int menu_id;
````

# Step 6:
### Do you need a gap?

The gap means the amount of space between two menu items. You intend to view the menu line-after-line(no gap between the menu items), then you might skip this step. (No gap means that each menu item displayed in each line, without any intervening blank line space.

If you want to have one line gap between each menu item, then use the following
````c++
int gap=1;
````

# Step 7:
### Run the menu!

Almost you are done... Now you just have to run the menu...

Use the following code (if you want to use gaping as stated in the previous step)
````c++
menu_id=menu(str, menu_items, no_items, gap);
````

And if you are not interested in using gaps, alternatively, use this
````c++
menu_id=menu(str, menu_items, no_items);
````

Once the above command is executed, the menu will show up and you will be able to use it with the ARROW KEYS. When the user presses the RETURN key, the menu id of the respective menu item is returned.

# Step 8:
### Handling the menu id!

After the menu id is returned, you would certainly need to handle it correctly for the further progress to be done.
The menu id is maintained with the respective order of the menu items, i.e., if the first menu item is selected, then menu id returned is zero, if the second one is selected, then menu id returned is 1.... if the nth one is selected, then the menu id returned id n-1.

Using the above example, the following would be the menu id returned

| If menu item selected | menu id returned |
| --------------------- | ---------------- |
| Apples                | 0                |
| Bananas               | 1                |
| Grapes                | 2                |
| Guava                 | 3                |
| Potato                | 4                |
| Tomato                | 5                |
| Ginger                | 6                |

You can later use a switch-case statement on this menu id to handle different menu items efficiently

Such as in the following code:
````c++
switch(menu_id)
{
	case 0:
		// when the first menu item is selected
		break;
	case 1:
		// when the second menu item is selected
		break;
	.
	.
	.
	case n:
		// when the (n+1)th menu item is selected
		break;
}

```` 

# Voila! You are done! :ok_hand: