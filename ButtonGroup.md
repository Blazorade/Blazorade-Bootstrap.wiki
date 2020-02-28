ButtonGroup Component
=====================

The [ButtonGroup component](https://getbootstrap.com/docs/4.4/components/button-group/) is used to group buttons together. Buttons in the same group are joined together.


Inheritance
-----------
`ButtonGroup` : [`BootstrapComponentBase`](BootstrapComponentBase)

Parameters
----------
|Name|Type|Description|
|----|----|-----------|
|Site|[ButtonSize?](ButtonSize)|Specifies the default size for buttons in the group.|


Examples
--------

### Basic button group

``` HTML
@using BlazorBootstrap.Components

<ButtonGroup>
    <Button Color="NamedColor.Success">Button #1</Button>
    <Button Color="NamedColor.Danger">Button #2</Button>
    <Button Color="NamedColor.Info">Button #3</Button>
</ButtonGroup>
```

### Specify button size

``` HTML
<ButtonGroup Size="ButtonSize.Large">
    <!-- All buttons will be large by default -->
    <Button>Button #1</Button>
    <Button>Button #2</Button>
</ButtonGroup>

```