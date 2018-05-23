Hello World! Welcome to the Visual-MenuCreator wiki!

> Simplicity is the ultimate sophistication. _-Leonardo da Vinci_

Keeping that in mind, an attempt to create a simpler menu has been taken into account. Remember those age-old menus where you would need to number the menu items: that would be a history now. This visual menu would take a lead to solve those complicated menu styling in a bliss, making it easier for the programmer for conveying menu under a better view.

Let's take a look into both the old and new menu styles before judging their pros and cons.
***

## Old: Numbered Menu Style

![Numbered menu style](https://user-images.githubusercontent.com/34955854/40404825-6f0e0ac2-5e77-11e8-8828-2e86e9e17289.PNG)

You have been making such weird menus before...

Now look into the code that it takes to build it:

````c++
int main()
{
	int menu_id;

	cout<<"1. Apples"<<endl;
	cout<<"2. Bananas"<<endl;
	cout<<"3. Grapes"<<endl;
	cout<<"4. Guava"<<endl;
	cout<<"5. Potato"<<endl;
	cout<<"6. Tomato"<<endl;
	cout<<"7. Ginger"<<endl;

	cout<<endl<<"Enter your choice: ";
	cin>>menu_id;

	cout<<endl<<"You entered menu_id: "<<menu_id;
	return 0;
}
````

Alternatively, consider the following styling.

***

## New: Visual Menu Style

![Visual menu style](https://user-images.githubusercontent.com/34955854/40405496-726c27fa-5e7a-11e8-9941-c37f46f23fbf.png)

What about this kind of menu?

With substansial less amout of code:

````c++
#include "menu_creator.cpp"

int main()
{
	position str;
	str.x=0;
	str.y=0;

	int no_items=7;
	char menu_items[no_items][260]={"Apples","Bananas","Grapes","Guava","Potato","Tomato","Ginger"};
	int menu_id;

	menu_id=menu(str, menu_items, no_items);

	cout<<"You entered menu_id: "<<menu_id+1;

	return 0;
}
````

It would be really a fun to use your ARROW KEYS to scroll along the menu items and press RETURN to selected the desired menu item. This kind of menu will help the user to visualize the menu in a better way to select an item with the indicator "->" than to scratch their heads searching for a respective number in the old menu style.