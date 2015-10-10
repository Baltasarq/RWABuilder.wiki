RWABuilder User Manual
======================

**RWABuilder** is a companion tool for **RWizard**. Its objective is to be able to assist in the process of building applications which will be launch from **RWizard**'s applications menu.

![RWABuilder in action](https://github.com/Baltasarq/RWABuilder/wiki/img/rwabuilder-intro.png)

In the image above you can see the basic elements of the application window:

- **Menu bar**: All the actions available in RWABuilder are gathered here.
    - **File**: it gathers the action related to saving and load applications.
        - New: Creates a new application.
        - Open: Loads an already existing application.
        - Save: saves the current application.
        - Save As: saves the current application with another name.
        - Quit: exits the application.
    - Edit: actions related to the management of the [[Menu structure|Menu-structure]].
        - **Add menu**: adds a menu under the selected menu component in the menu structure. Menus can only be added under other menus.
        - **Add function**: creates a new function under the selected menu component in the menu structure. Function can only be created under menus or graphic menus.
        - **Add pdf file path**: creates a new reference to an existing PDF file.
        - **Add separator**: adds a separator to the menu.
        - **Add graphic menu**: creates a graphic menu. Graphics menu can only have functions under them.
    - **Tools**: convenient actions related to the app itself.
        - **Properties**: opens the properties editor of the app.
        - **Preview**: opens the preview of the [[Menu structure|Menu-structure]] being created for the application.
    - **Help**:
        - **Help**: launches the web of this user manual for RWABuilder.
        - **Web**: launches the web of RWizard.
        - **Show log**: shows the events log of the application.
        - **About**: shows info about **RWABuilder**.
- **Tool bar**: The most common actions are available here. In the image: New, Load, Save, Save as, Preview, App Properties, and Quit.
- [[Menu structure|Menu-structure]]: In this panel (the left part of the main window) the structure of the menu for the application is shown.
    - Menu components manager: sitting at the right side of the menu structure panel, menu components can be moved up, down, or even removed.
- [[Property sheet|Property-sheet]] for the selected menu component: this the right panel of the application. It contains an editor which allows the user to modify the menu component selected on the menu structure.
    - Arguments manager: It allows to add new argument to a function, edit the function call arguments for this function (in a separate dialog), and remove function arguments.
