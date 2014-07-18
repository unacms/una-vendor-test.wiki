Menus in Dolphin U can have very different representation, it can be regular site menus, action buttons, popups with some choice, it can be with icons or not, be vertical or horizontal. There are more than 10 different menu layouts available by default. 

To create new menu we need to create new **menu set** first, then add menu items to it, then create new menu with just created menu set. Menu set is just a list of items, nothing else, while full menu is a combination of menu set (menu items), design, visibility settings and some other parameters.

### We will add action like menu to the newly created page.  

Go to:  
_Studio > Developer > Select menu builder in the left vertical menu > Sets > click 'Add New Set' Button_

Enter the following values in the popup:

TODO: menu-set-add.png 

**Module:** `Test` - our module name  
**Set:** `vnd_test_actions` - internal menu set name  
**Title:** `_vnd_test_menu_set_actions` - menu set title to show in Studio (translated as 'Test Actions')  
**Deletable:** _no_  

Then click "0 items" link for just added menu set. There are menu items for out set there, since we have just added new set, there is no any item, so let's add some. Click "Add New Item" button and enter the following in popup:

TODO: menu-item-add.png 

**Module:** `Test` - our module name (should be set automatically)  
**Set:** `vnd_test_actions` - menu set the item belongs to (should be set automatically)  
**Name:** `test-help` - menu item name, menu item is selected automatically if page URI is the same as menu item name  
**System Title:** `_vnd_test_menu_sys_item_help` - menu title to show in Studio (translated as 'Help')  
**Title:** `_vnd_test_menu_item_help` - menu title to show for user (translated as 'Help')  
**Link:** `javascript:void(0);` - href of the link  
**OnClick:** `alert('This is very easy module, no help is needed!')` - onlick of the link  
**Target:** _[leave empty]_ - target of the link  
**Icon:** _[leave empty]_ - menu item icon, font icon name should be specified there, different menu layouts may display icons or not  
**Submenu Object:** _[leave empty]_ - submenu name, menus support unlimited hierarchy  
**Copyable:** _yes_ - make item copyable to other menus  

Then add one more menu item with link to your site and name it Support, for example.




  









**Name:** `vnd_test_actions` - internal menu name  
**Module:** `Test` - our module name  
**Title:** `_vnd_test_menu_actions` - menu title to show in Studio  
