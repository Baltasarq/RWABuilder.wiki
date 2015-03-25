Converting Xml v1 to Xml v2
===========================

Xml v1 (from now on, "old" data files) have a very simple scheme, in which the root is *Menue*. The name of the root menu is the very same name of the file.

```XML
<?xml version="1.0" encoding="UTF-8"?>
<Menue>
    <!-- more things... -->
</Menu>
```

Xml v2 (from now on "new" data files), have a slightly more complex scheme, in which the root is *RWApp*. Note that the name of the file is no longer important.

```XML
<?xml version="1.0" encoding="UTF-8"?>
<RWApp Date="2015-03-25">
    <Menu Name="Example">
    <!-- more things... -->
    </Menu>
</RWApp>
```

The root node, *RWApp*, always fives the information of the date, in the ISO 8601 format: YYYY-MM-DD. Alternatively, it can also give the e.mail of the author of the application, as shown below.

```XML
<?xml version="1.0" encoding="UTF-8"?>
<RWApp AuthorEmail="jbgarcia@uvigo.es" Date="2015-03-25">
    <Menu Name="Example">
    <!-- more things... -->
    </Menu>
</RWApp>
```

The *RWApp* tag has exactly only one sub tag: a *Menu*. This menu is the top menu of the application, and will be the name of the application shown in the **RWizard** applications menu.

**Functions** can have various *ExecuteOnce* sub-tags, one per line of instructions. In the new XML format, there is only one *ExecuteOnce* sub-tag, with a single contents separated by new lines (marked as '\n' in the example below).

Old XML file:
```XML
<Menue>
<MenueEntry Name="Factors affecting species richness">
<Function Name="Factors" HasData="TRUE" DefaultData="data(Sharks)" PreCommand="@_Build_AdWorld_">
  <ExecuteCommandOnce Name="require(MapsR)"/>
  <ExecuteCommandOnce Name="data(adworld)"/>
  <!-- more things... -->
</Function>
</Menue>
```

New XML file:
```XML
<RWApp Date="2015-03-24">
<Menu Name="Factors">
<Menu Name="Factors affecting species richness">
<Function Name="Factors" HasData="TRUE" DataHeader="TRUE" PreCommand="@_Build_AdWorld_">
  <Data Name="data(Sharks)"/>
  <ExecuteCommandOnce>require(MapsR)\ndata(adworld)</ExecuteCommandOnce>
  <!-- more things... -->
</Function>
</Menu>
</RWApp>
```
(please note that you don't have to type '\n', but press ENTER).

The *Data* attribute of **Function** can be left as is, unless attributes *EndColumn* and *StartColumn* do also appear. In that case, **Data** will be a subtag of **Function**, containing the columns information.

Old XML file:
```XML
<Menue>
<MenueEntry Name="Factors affecting species richness">
<Function Name="Factors1" HasData="TRUE" DefaultData="data(Sharks)" PreCommand="@_Build_AdWorld_">
<!-- more things... -->
</Function>
<Function Name="Factors2" HasData="TRUE" DefaultData="data(Sharks)" StartColumn="2" PreCommand="@_Build_AdWorld_">
<!-- more things... -->
</Function>
</Menue>
```

New XML file:
```XML
<RWAPP Date="2015-03-25">
<Menu Name="Factors">
<Menu Name="Factors affecting species richness">
<Function Name="Factors1" HasData="TRUE" Data="data(Sharks)" PreCommand="@_Build_AdWorld_">
<!-- more things... -->
</Function>
<Function Name="Factors2" HasData="TRUE" PreCommand="@_Build_AdWorld_">
<Data Name="data(Sharks)" StartColumn="2" />
<!-- more things... -->
</Function>
</Menu>
</RWApp>
```

The following text replacements can be done automatically using any text editor. Note that sometimes blanks are included, and they are important. Do not type the single quotes.

- 'MenuEntry' -> 'Menu'
- 'SetArgument' -> 'Argument'
- 'RequiredArgument' -> 'Argument Required="True" '
- 'ReadOnlyArgument' -> 'Argument ReadOnly="True" '
- 'DataColumnsViewer' -> 'DataColumns'
- 'DataValuesViewer' -> 'DataValues'

The remaining problems will be signaled out by RWABuilder while trying to load a semi-converted XML file. The most typical is that, in the old XML files, a required or a read only argument has to be mentioned twice. The first time, the basic data was set, the second time it was only stated that it was read only or required. In that cases, RWABuilder will complain about the argument being repeated. The old XML file for FactorsR is shown below.

```XML
<Menue>
<MenueEntry Name="Factors affecting species richness">
<Function Name="Factors" HasData="TRUE" DefaultData="data(Sharks)" PreCommand="@_Build_AdWorld_">
  <ExecuteCommandOnce Name="require(MapsR)"/>
  <ExecuteCommandOnce Name="data(adworld)"/>
  <Argument Name="Area" Viewer="Map" Tag="adworld1"/>
  <Argument Name="exclude" Viewer="Map" Tag="adworld2"/>
  <RequiredArgument Name="data"/>
  <RequiredArgument Name="varInteresX"/>
  <RequiredArgument Name="varInteresY"/>
  <Argument Name="varInteresX" Viewer="DataColumnsViewer" AllowMultiSelect="TRUE"/>
  <Argument Name="varInteresY" Viewer="DataColumnsViewer" AllowMultiSelect="FALSE"/>
  <FunctionArgument Name="pairs" Function="pairs" Variant="\method{pairs}{default}">
    <ReadOnlyArgument Name="x"/>
    <SetArgument Name="main" Value="NULL"/>
    <SetArgument Name="cex.main" Value="2"/>
    <SetArgument Name="lower.panel" Value="panel.smooth"/>
    <SetArgument Name="upper.panel" Value="panel.reg"/>
    <SetArgument Name="diag.panel" Value="panel.hist"/>
    <SetArgument Name="cex" Value="1.2"/>
    <SetArgument Name="pch" Value="24"/>
    <SetArgument Name="bg" Value="'#B2DFEEFF'"/>
    <SetArgument Name="col.smooth" Value="'red'"/>
    <SetArgument Name="line.col" Value="'red'"/>
    <SetArgument Name="cex.labels" Value="1"/>
    <SetArgument Name="font.labels" Value="2"/>
  </FunctionArgument>
  <FunctionArgument Name="ksvm" Function="ksvm" Variant="\S4method{ksvm}{matrix}">
    <ReadOnlyArgument Name="x"/>
    <ReadOnlyArgument Name="data"/>
    <SetArgument Name="prob.model" Value="FALSE"/>
  </FunctionArgument>
</Function>
</MenueEntry>
<Separator/>
<PDF Name="FactorsR-manual.pdf"/>
</Menue>
```

A partially converted (after text replacements) is shown below, sporting the argument repetition.

```XML
<RWApp Date="2015-03-24">
<Menu Name="Factors">
<Menu Name="Factors affecting species richness">
<Function Name="Factors" HasData="TRUE" DataHeader="TRUE" PreCommand="@_Build_AdWorld_" Data="data(Sharks)">
  <ExecuteCommandOnce>require(MapsR)</ExecuteCommandOnce>
  <ExecuteCommandOnce>data(adworld)</ExecuteCommandOnce>
  <Argument Name="Area" Viewer="Map"/>
  <Argument Name="exclude" Viewer="Map" />
  <Argument Name="data" />
  <Argument Required="TRUE" Name="data"/>
  <Argument Required="TRUE" Name="varInteresX"/>
  <Argument Required="TRUE" Name="varInteresY"/>
  <Argument Name="varInteresX" Required="TRUE" Viewer="DataColumns" AllowMultiSelect="TRUE" />
  <Argument Name="varInteresY" Required="TRUE" Viewer="DataColumns" AllowMultiSelect="TRUE" />
  <FunctionArgument Name="pairs" Function="pairs" Variant="\method{pairs}{default}">
    <Argument Name="x"/>
    <ReadOnlyArgument Name="x" />
    <Argument Name="main" Value="NULL"/>
    <Argument Name="cex.main" Value="2"/>
    <Argument Name="lower.panel" Value="panel.smooth"/>
    <Argument Name="upper.panel" Value="panel.reg"/>
    <Argument Name="diag.panel" Value="panel.hist"/>
    <Argument Name="cex" Value="1.2"/>
    <Argument Name="pch" Value="24"/>
    <Argument Name="bg" Value="#B2DFEEFF"/>
    <Argument Name="col.smooth" Value="red"/>
    <Argument Name="line.col" Value="red"/>
    <Argument Name="cex.lablels" Value="1"/>
    <Argument Name="fonts.labels" Value="2"/>
  </FunctionArgument>
  <FunctionArgument Name="ksvm" Function="ksvm" Variant="\S4method{ksvm}{matrix}">
    <Argument Name="x" />
    <Argument ReaDOnly="TRUE" Name="x" />
    <Argument Name="data"/>
    <Argument ReadOnly="TRUE" Name="data"/>
    <Argument Name="prob.model" Value="FALSE"/>
  </FunctionArgument>
</Function>
</Menu>
<Separator/>
<PDF Name="FactorsR-manual.pdf"/>
</Menu>
</RWApp>
```
For instance, in the **Factors** function, arguments *data*, *varInteresX* and *varInteresY* are repeated, and their contents must be mixed into only one tag. The same happens in the function argument ksvm of **Factors**, with arguments *x* and *data*.


A totally converted new XML for FactorsR is shown below:

```XML
<RWApp Date="2015-03-24">
<Menu Name="Factors">
<Menu Name="Factors affecting species richness">
<Function Name="Factors" HasData="TRUE" DataHeader="TRUE" PreCommand="@_Build_AdWorld_" Data="data(Sharks)">
  <ExecuteCommandOnce>require(MapsR)\ndata(adworld)</ExecuteCommandOnce>
  <Argument Name="Area">
    <Viewer Type="Map"/>
  </Argument>
  <Argument Name="exclude">
    <Viewer Type="Map"/>
  </Argument>
  <Argument Name="data" Required="TRUE">
    <Viewer Type="Plain"/>
  </Argument>
  <Argument Name="varInteresX" Required="TRUE" AllowMultiSelect="TRUE">
    <Viewer Type="DataColumns"/>
  </Argument>
  <Argument Name="varInteresY" Required="TRUE" AllowMultiSelect="TRUE">
    <Viewer Type="DataColumns"/>
  </Argument>
  <FunctionArgument Name="pairs" Function="pairs" Variant="\method{pairs}{default}">
    <Argument Name="x" ReadOnly="True"/>
    <Argument Name="main" Value="NULL"/>
    <Argument Name="cex.main" Value="2"/>
    <Argument Name="lower.panel" Value="panel.smooth"/>
    <Argument Name="upper.panel" Value="panel.reg"/>
    <Argument Name="diag.panel" Value="panel.hist"/>
    <Argument Name="cex" Value="1.2"/>
    <Argument Name="pch" Value="24"/>
    <Argument Name="bg" Value="#B2DFEEFF"/>
    <Argument Name="col.smooth" Value="red"/>
    <Argument Name="line.col" Value="red"/>
    <Argument Name="cex.lablels" Value="1"/>
    <Argument Name="fonts.labels" Value="2"/>
  </FunctionArgument>
  <FunctionArgument Name="ksvm" Function="ksvm" Variant="\S4method{ksvm}{matrix}">
    <Argument Name="x" ReadOnly="True"/>
    <Argument Name="data" ReadOnly="True"/>
    <Argument Name="prob.model" Value="FALSE"/>
  </FunctionArgument>
</Function>
</Menu>
<Separator/>
<PDF Name="FactorsR-manual.pdf"/>
</Menu>
</RWApp>
```