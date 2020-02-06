Spinner Component
=================

The [Spinner component](https://getbootstrap.com/docs/4.4/components/spinners/) is used to indicate a loading state of a UI element or page.


Parameters
----------

|Name|Type|Description|
|----|----|-----------|
|Size|[SpinnerSize](SpinnerSize)|The size of the spinner. Defaults to [`SpinnerSize.Normal`](SpinnerSize).|
|Type|[SpinnerType](SpinnerType)|The type of spinner. Defaults to [`SpinnerType.Border`](SpinnerType).|


Inheritance
-----------

The Spinner component extends the [`ColoredBootstrapComponentBase`](ColoredBootstrapComponentBase) base class, so all parameters defined on that class are also available on the `Spinner` component, like the `Color` property.


Examples
--------

### Defining sizes
Shows you how you can create spinners with different sizes.

``` HTML

<Spinner Size="SpinnerSize.Normal" />
<Spinner Size="SpinnerSize.Small" />

```

