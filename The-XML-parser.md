XML Parser
==========

The XML parser is the source code that deals with the XML files that RWABuilder produces, to be consumed by RWizard.

The *key class* is **MenuDesign**, which holds a root object of class **RootMenu**. From this object, accessible from the *Root* properties, all the elements of the menu are hanged.

The source code can be found in the namespace **RWABuilder.Core**.

Creating a menu from scratch
============================
You only need to create a **MenuDesign** object and *Add()* items derived from **MenuComponent**. For example, the following code creates a menu with a function, a separator and a PDF file.

```C#
 var menu = new MenuDesign();
 menu.Root.Add( new Function( "f", menu.Root ) );
 menu.Root.Add( new Separator( menu.Root ) );
 menu.Root.Add( new PDFFile( "file1.pdf", menu.Root) );
```

Note that you must also provide the parent (the menu the element pertains to) when creating the **MenuComponent**.

Creating a menu from a given file
=================================

In this case, the menu structure is loaded from a XML file in RWABuilder/RWizard format.

```C#
var menu = MenuDesign.LoadFromFile( "/path/to/file.xml" );
Console.WriteLine( "There are {0} items in the root menu level", menu.Root.MenuComponents.Count );
```

In any **Menu**, being the **RootMenu** or a **RegularMenu**, you can access the existing menu components by accessing the property *MenuComponents*.

Saving a menu
=============

Once a menu has been created or modified, it can be saved to a file. The following code creates a menu and saves it to the current directory as example.xml:

```C#
var menu = new MenuDesign();
menu.Root.Add( new Function( "f", menu.Root ) );
menu.Root.Add( new Separator( menu.Root ) );
menu.Root.Add( new PDFFile( "file1.pdf", menu.Root) );
menu.SaveToFile( "example.xml" );
```

Exceptions
==========

Both loading and saving, it is possible that exceptions derived form **System.IO.IOException** are thrown if the file cannot be created, and from **System.Xml.XmlException** in case the document is malformed. The code automatically creates a log, but in order to use it you must call _AppInfo.BuildLog()_, AND have the symbol TRACE defined in the compiler options. Note that this has nothing to do with debug information generation.
