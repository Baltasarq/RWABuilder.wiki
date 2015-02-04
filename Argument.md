Argument
========

The purpose of the argument tag is to be able to specify arguments for functions and function calls. The possible values are as follows.

* Name: The name of the argument
* Value: Its value, when it is known.
* Required: TRUE/FALSE depending on whether it is required.
* ReadOnly: TRUE/FALSE depending on whether it is editable.
* AllowMultiselect: TRUE/FALSE depending on whether multiple values at a time can be selected.
* Depends: Connects this argument to an existing variable, making it possible to select from the categories of the second.
* Description: Help info about the argument.
* Viewer: Plain, DataColumns, DataValues, Map, TaxTree, SimpleValueSet, MultiValueSet, SimpleColorPicker, MultiColorPicker. The *viewer* tag can set values for the viewer (when *type* is *SimpleValueSet* or *MultiValueSet*).

```XML
<Argument
    Name="<name>"
    Value="<value>"
    DependsFrom="<depends>"
    Required="TRUE/FALSE"
    ReadOnly="TRUE/FALSE"
    AllowMultiSelect="TRUE/FALSE" >
    
    <Description>
        <Text Language="ES">Help info</Text>
    </Description>

    <Viewer
            Type="Plain/DataColumns/DataValues/Map/TaxTree/
                  SimpleValueSet/MultiValueSet/SimpleColorPicker/MultiColorPicker">
            [<Data>CSV values</Data> <!--when type is Simple/MultiValueSet -->]
    </Viewer>
</Argument>
```

Occurrence frequency
--------------------

The most used fields are: Name, Value, ReadOnly y Multiselect.
After that, DependsFrom is somewhat frequent.
