# Xml Format v2
## Introduction
This is a companion application to RWizard, which has the objective of creating the so called applications in RWizard. These are menus capable of launching functions in R, for example.

For the rest of the document, it is assumed that the file is called example.xml. Also note that, though tags appear in a mixed upper and lower case, the XML engine of RAppMenu is case insensitive.

## Format of the XML for the applications Menu

### The Root tag: RWapp

The root of the XML document is **RWapp**. This tag does not have a corresponding name attribute, in contrast to all other tags in this XML format. Note that the name of the menu name is no more taken from the name of the file.

**Syntax**
```HTML
<RWapp AuthorEmail="john@doe.com" Date="2015-02-18">
</RWapp>
```

**Example**
```HTML
<RWapp AuthorEmail="jbgarcia@uvigo.es" Date="2015-02-18">
</RWapp>
```

The following attributes are available, though optional:
- *AuthorEmail*: The e.mail of the author (defaults to empty).
- *Date*: The creation date of the app, following as in ISO 8601 (defaults to the current date).
- *RequiredPackages*: Path to a file in text format, which is a list of required packages.
- *WindowsBinaries*: Path to a Zip file, which are the windows binaries for the package.
- *SourceCode*: Path to a tgz file, the source code for the package, compressed.

### The Menu tag

The **Menu** tag is used whenever a new submenu is needed, allowing to nest menus inside menus. However, there is always the need of a **Menu** tag just under the **RWapp** tag. This is mandatory. The **Menu** tag has a *name* attribute, and in case of the first **Menu** tag, just under **RWapp**, will be the name of the whole app, and therefore the name of the menu entry under the applications menu in RWizard. Again, note that the name of the menu name is no more taken from the name of the file.

**Syntax for the root menu**
```HTML
<RWapp AuthorEmail="john@doe.com" Date="2015-02-18">
<Menu Name="my_app_name">
    <!-- ... -->
</Menu>
</RWapp>
```

**Example**
```HTML
<RWapp AuthorEmail="jbgarcia@uvigo.es" Date="2015-02-18">
<Menu Name="MathApp">
    <!-- ... -->
</Menu>
</RWapp>
```

**Shown as**
```
MathApp ->
```

**Syntax**
```HTML
<Menu Name="menu_name">
    <!-- ... -->
</Menu>
```

**Example**
```HTML
<RWapp AuthorEmail="jbgarcia@uvigo.es" Date="2015-02-18">
<Menu Name="MathApp">
    <Menue Name="Geometric">
    </Menu>
    <Menu Name="Manuals">
        <!-- ... -->
    </Menu>
</Menu>
</RWapp>
```

**Shown as**
```
MathApp -> Geometric ->
           Manuals   ->
```

### PDF File

*PDF file* entries are a way to launch a PDF viewer for a given PDF document.

**Syntax**
```HTML
<PDF Name="name_of_PDF_file" />
```

**Example**
```HTML
<RWapp AuthorEmail="jbgarcia@uvigo.es" Date="2015-02-18">
<Menu Name="MathApp">
    <Menue Name="Geometric">
    </Menu>
    <Menu Name="Manuals">
        <PDF Name="geometric_functions.pdf"/>
    </Menu>
</Menu>
</RWapp>
```

**Shown as**
```
MathApp -> Geometric ->
        -> Manuals   -> geometric_functions.pdf
```

Separators
---------

Separators make it possible to divide the menu in parts, specially when a group of options are not really correlated to another group of options.

**Syntax**
```HTML
<Separator />
```

**Example**
```HTML
<RWapp AuthorEmail="jbgarcia@uvigo.es" Date="2015-02-18">
<Menu Name="MathApp">
    <Menue Name="Geometric">
    </Menu>
    <Separator />
    <Menu Name="Manuals">
        <PDF Name="geometric_functions.pdf"/>
    </Menu>
</Menu>
</RWapp>
```

**Shown as**
```
MathApp -> Geometric ->
           ---------
           Manuals   -> geometric_functions.pdf
```

Functions
---------

Functions are central for RWizard Applications. This allows to call existing functions from within RWizard, with a set of parameters and options.

**Syntax**
```HTML
<Function Package="package_name" Name="function_name"
        [Caption="caption_in_menu_for_function"]
        [Default="true/false"]
        [HasData="true/false"] [Data="value"]
        [DataHeader="true/false"]
        [RemoveQuotationMarks="true/false"]
        [StartColumn="1"]
        [EndColumn="1"]
        [PreCommand="value"]>

        [<ExecuteOnce Name="value" />]*


        [<Argument... />]*
</Function>
```

- **Argument** are the possible arguments for the function.
- **Caption** is the text that will be visible in the menu entry. If present, it is used instead of the function name. If not present or empty, the function name will be used instead.
- **Default** indicates whether this function has its default values.

**Example**
```HTML
<RWapp AuthorEmail="jbgarcia@uvigo.es" Date="2015-02-18">
<Menu Name="MathApp">
    <Menu Name="Numeric">
        <Function Package="base-package" Name="pow">
                <Argument Name="x" Required="TRUE" />
                <Argument Name="y" />
        </Function>
        <Function Package="base-package" Name="sqrt">
                <Argument Name="x" Required="TRUE" />
        </Function>
    </Menu>
    <Menu Name="Geometric">
        <Function Package="base-package" Name="sin">
                <Argument Name="x" Required="TRUE" />
        </Function>
        <Function Package="base-package" Name="cos">
                <Argument Name="x" Required="TRUE" />
        </Function>
    </Menu>
    <Separator />
    <Menu Name="Manuals">
        <PDF Name="numeric_functions.pdf"/>
        <PDF Name="geometric_functions.pdf"/>
    </Menu>
</Menu>
</RWapp>
```

**Shown as**
```
MathApp -> Numeric   -> pow
                        sqrt
           Geometric -> sin
                        cos
           ---------
           Manuals   -> numeric_functions.pdf  
                        geometric_functions.pdf
```

### Argument

The purpose of the argument tag is to be able to specify arguments for functions and function calls. The possible values are as follows.

* Name: The name of the argument
* Value: Its value, when it is known.
* Required: TRUE/FALSE depending on whether it is required.
* IsDataArgument: TRUE/FALSE depending on whether this argument is a "DATA" argument.
* ReadOnly: TRUE/FALSE depending on whether it is editable.
* AllowMultiselect: TRUE/FALSE depending on whether multiple values at a time can be selected.
* DependsFrom: Connects this argument to an existing variable, making it possible to select from the categories of the second. If viewer is *TaxTree* (see below), then it is saved with the **SecondValueField** tag.
* Description: Help info about the argument.
* Viewer: Plain, DataColumns, DataValues, Map, TaxTree, ValueSet, ColorPicker, FontPicker. The *viewer* tag can determine a set values for the viewer (when *type* is *ValueSet*). Take into account that, for backwards compatibility reasons, the viewer info can be loaded from an attribute of Function, when is simple (i.e., there is no data information).
* Data: This can also appear as an attribute for Function when it is simple (i.e., no start and end columns information is needed). The main information is the value for the data field, but it can also include the start column and end column information.

```XML
<Argument
    Name="<name>"
    Value="<value>"
    DependsFrom="<depends>"
    Required="TRUE/FALSE"
    IsDataArgument="TRUE/FALSE"
    ReadOnly="TRUE/FALSE"
    AllowMultiSelect="TRUE/FALSE" >
    
    <Description>Help info</Description>

    <Viewer
            Type="Plain/DataColumns/DataValues/Map/TaxTree/ValueSet/ColorPicker">
            [<Data>CSV values</Data> <!--when type is ValueSet -->]
    </Viewer>
</Argument>
```

**Occurrence frequency**

The most used fields are: *Name*, *Value*, *ReadOnly* and *AllowMultiselect*.
After that, *DependsFrom* is somewhat frequent.

### Graphic menus

These are submenus which show an image for each function.

**Syntax**
```HTML
<GraphicMenu Name="menu_name" ImageWidth="16..250" ImageHeight="16..250" MinNumberColumns="1">
        <GraphicEntry Image="/path/to/file.png" ImageTooltip="help">
            <Function Package="package_name" Name="function_name" ...>
            </Function>
        </GraphicEntry>
</GraphicMenu>
```

**Example**
```HTML
<RWapp AuthorEmail="jbgarcia@uvigo.es" Date="2015-02-18">
<Menu Name="GraphApp">
<GraphicMenu Name="Graph menu of numeric functions" ImageWidth="64" ImageHeight="64">
        <GraphicEntry Image="pow.png" ImageTooltip="powers a given base to an exponent">
                <Function Package="base-package" Name="pow">
                        <Argument Name="base" Required="TRUE" />
                        <Argument Name="exponent" Required="TRUE" />
                </Function>
        </GraphicEntry>
        <GraphicEntry Image="sqrt.png" ImageTooltip="square root">
                <Function Package="base-package" Name="sqrt">
                        <Argument Name="x" Required="TRUE" />
                </Function>
        </GraphicEntry>
</MenuEntry>
```