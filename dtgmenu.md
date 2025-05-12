# Telegram Bot - DTGMenu Functionality

## This is what DTGMenu does to make its menu structure:

1. Read all ***DTGMenu_Static_submenus*** from the Configuration. Default **Misc** button with functions.
2. Read all Rooms from Domoticz and make the **Rooms Menu**.
3. Read all devices/scenes in the room and show them as buttons with their current status -> **Room Devices Menu.**
4. When you select a device, a 3rd level menu is shown at the top which gives you the pre-defined actions for the device type.
5. Currently supports "Lighting 2" => Switch (On/Off) and Dimmers (On/Off and pre-defines levels) but also ? for a manual option to specify the level.
6. Also the option to just show the weather/ temperature info on a menu with buttons.(image 3)
7. Static options: This will allow for any bash/lua commands to start them via the menu with also the option to prompt for a parameter before running that command.
8. It does also have language support so the below Dutch standard replies will be available in any language we define and we plan to use the Domoticz settings as the language to use.

## Example Bottom Keyboard screenshots:

  ![Menu 1](images/DTGBOTMENU_keyboard_menu1.png?raw=true "DTGMenu")  
  **Rooms Menus**

## Example Inline Keyboard screenshots:

  ![Menu 1](images/DTGBOTMENU_inline_menu1.png?raw=true "DTGMenu")  
  **Rooms Menus with FullMenu disabled**

  ![Menu 1](images/DTGBOTMENU_inline_menu2.png?raw=true "DTGMenu")  
  **Rooms Menus with FullMenu enabled**
