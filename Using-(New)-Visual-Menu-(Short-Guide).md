````c++
#include "menu_creator.cpp" // include nessecasry files

int main()
{
	position str; // declare and initialise the staring postion of the menu
	str.x=0;
	str.y=0;

        // initialise all nessecasry arguments
	int no_items=7;
	char menu_items[no_items][260]={"Apples","Bananas","Grapes","Guava","Potato","Tomato","Ginger"};
	int menu_id;

        int gap=1; // declare and initialise gap if needed

	menu_id=menu(str, menu_items, no_items); // without gap

	//menu_id=menu(str, menu_items, no_items, gap); // with gap

	system("cls");

	switch(menu_id) // use the menu id for further purposes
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

	return 0;
}
````