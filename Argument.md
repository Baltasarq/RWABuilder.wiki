# Argument

The purpose of the argument tag is to be able to specify arguments for functions and function calls. The possible values are as follows.

* Name: The name of the argument
* Value: Its value, when it is known.
* Required: TRUE/FALSE depending on whether it is required.
* ReadOnly: TRUE/FALSE depending on whether it is editable.
* AllowMultiselect: TRUE/FALSE depending on whether multiple values at a time can be selected.
* Tag: ?
* Depends: ?
* Viewer: Plain, DataColumns, DataValues, Map, TaxTree.

```XML
<Argument
    Name="<name>"
    Value="<value>"
    Tag="<tag>"
    Depends="<depends>"
    Required="TRUE/FALSE"
    ReadOnly="TRUE/FALSE"
    AllowMultiSelect="TRUE/FALSE"
    Viewer="Plain/DataColumns/DataValues/Map/TaxTree" />
```
