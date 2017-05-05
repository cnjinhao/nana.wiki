# Basic Usage
There are examples illustrate the basic usage for creating and displaying a menu.
```C++
#include <nana/gui.hpp>
#include <nana/gui/widgets/menu.hpp>

int main()
{
	using namespace nana;

	//Define a handler for menu item.
	auto handler = [](menu::item_proxy& ip) {
		msgbox msg("Menu Clicked");
		msg<<ip.text();
		msg.show();
	};

	//Define a menu with 2 items
	menu m;
	m.append("Menu Item 0", handler);
	m.append("Menu Item 1", handler);

	//Define a form
	form fm;
	fm.events().mouse_up([&](const arg_mouse& arg){
		//When release the mouse right button, display the pop-up menu
		//at the position of cursor.
		if (mouse::right_button != arg.button)
			return;
		
		m.popup_await(fm, arg.pos.x, arg.pos.y);
		//or
		//m.popup(fm, arg.pos.x, arg.pos.y);
	});

	fm.show();
	exec();
	return 0;
}
```
Another example: using menu as an local variable.
```C++
int main()
{
	using namespace nana;

	form fm;
	fm.events().mouse_up([](const arg_mouse& arg){
		if (mouse::right_button != arg.button)
			return;
		
		auto handler = [](menu::item_proxy& ip) {
			msgbox msg("Menu Clicked");
			msg << ip.text();
			msg.show();
		};

		menu m;
		m.append("Menu Item 0", handler);
		m.append("Menu Item 1", handler);

		m.popup_await(arg.window_handle, arg.pos.x, arg.pos.y); //Good
		//or
		//m.popup(arg.window_handle, arg.pos.x, arg.pos.y); //Bad
	});

	fm.show();
	exec();
	return 0;
}
```
In the second example, the `menu` is defined as a local variable. If displays the menu by calling `menu::popup`, the menu window will be closed immediately, even never see a menu window displayed. Because `menu::popup` doesn't block until the menu window gets closed, the menu will be destructed when exits the mouse-up event handler.