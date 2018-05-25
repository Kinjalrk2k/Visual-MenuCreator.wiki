Geeks might be pretty wondering: how to use this program to present a visual menu before you...

All confusions regarding how to use this menu will be sorted out here...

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

Follow the diagram given in the menu_creator.cpp(also presented below:)
````c++
/*	NOTE: x and y postion elements are based on the coordinate system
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
