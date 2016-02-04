The **Package** class is the one in charge to save and retrieve **RWizard** applications. There are three uses cases that are interesting to remark.

## Creating a package
The way to create a package is straightforward: just call the constructor of the class. There are two possibilities: either you have a **MenuDesign** ready to be stored in the package, or you don't have anything and want to create all from scratch.

```C#
var menuDesign2 = new MenuDesign();
var package1 = new Package(); 
var package2 = new Package( menuDesign2 );
var menuDesign1 = Package.MenuDesign;
```

Either way, you can access the **MenuDesign** via the _MenuDesign_ property. Using this property, you have access to the whole [[MenuDesign structure|The-XML-Parser]].

## Loading a package from a given file
Once you have a path to a _*.rwa_ file, it is easy to have it loaded in memory using the _Unpack()_ method.

```C#
var package = Package.Unpack( "/path/to/file.rwa" );
var menuDesign = package.MenuDesign;
string pathToPackage = package.PathToDir;
```

You can have access to the directory in which the package has been unpackaged via the _PathToDir()_ method. The manifest file is right there, its name being **Package.ManifestFileName**. All files are accessible via the property _ResourceFiles_. You can easily distinguish between PDF and graphic files by using the _PdfFiles_ and the _GrfFiles_ properties.

## Saving a package
The class **Package** takes care of all the steps needed to create _rwa_ file, as expected. It is as easy as calling the method _Pack(p)_ being _p_ a path to a file.

```C#
var package = Package.Unpack( "/path/to/file.rwa" );
package.MenuDesign.Name = "new_name";
package.Pack( "/path/to/file2.rwa" );
```
