Property sheet for functions
============================

![Property sheet showing the properties of function newFunction1](https://github.com/Baltasarq/RWABuilder/wiki/img/property-sheet.jpg)

The editor for functions is the more complex one, since functions are central for RWizard's applications.

Properties are organized in two tabs: basic and extended.
- **Basic**: The most useful and used characteristics to set for functions in general.
  - **Name**: The name of the function to invoke.
  - **Caption**: The text that will appear on the menu, representing this function.
  - **Options**: *Data* means that the user will have the opportunity to introduce some data for this function, maybe even some example data as set in the *Data* properties group. *Data header* and *quotes* are related to the specific use of *Data* in the function.
  - **Example data**: allows to use data with the application, taking from the selected sample the columns set with *Start column* and *end column*.
  - **Pdf Manual**: Sets the manual (and the page inside the manual) in which this function is described, or at least the concepts around this function are discussed. In order to be able to use this property, it is mandatory to include at least one [[PDF reference|property-sheet-pdf]] in the [[application's menu structure|Menu-structure]].
  - **Arguments**: The use of arguments deserves its own [[section|Property-sheet-arguments]]. The arguments manager (the buttons on the bottom) is basically used in order to add or remove arguments.
- **Extended**: Those properties for functions that are seldom used.
  ![Extended tab of the property sheet showing the properties of function newFunction1](https://github.com/Baltasarq/RWABuilder/wiki/img/property-sheet-function-extended-tab.jpg)
  - **Package name**: This is used in order to locate the function when it is not in the builtins package of R, nor in the current application's package.
  - **Pre-Command**: This is a command (or a group of commands which) is always executed before calling the function.
  - **Execute once**: This is a command (or a group of commands= which is executed jut once: before the function's first call).
