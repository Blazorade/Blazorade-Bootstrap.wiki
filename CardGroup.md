CardGroup Component
===================

[Card groups](https://getbootstrap.com/docs/4.4/components/card/#card-groups) in Bootstrap allow you to group several cards into one unit with various characteristics.


Inheritance
-----------
CardGroup : [`BootstrapComponentBase`](BootstrapComponentBase)


Parameters
----------
|Name|Type|Description|
|----|----|-----------|
|Type|[CardGroupType](CardGroupType)|The type of group. Defaults to [CardGroupType.Group](CardGroupType).|


Examples
--------

### Card Group
``` HTML
<CardGroup Type="CardGroupType.Group">
    <Card Title="Card 1" />
    <Card Title="Card 2" />
</CardGroup>
```

### Card Deck
``` HTML
<CardGroup Type="CardGroupType.Deck">
    <Card Title="Card 1" />
    <Card Title="Card 2" />
</CardGroup>
```

### Card Columns
``` HTML
<CardGroup Type="CardGroupType.Columns">
    <Card Title="Card 1" />
    <Card Title="Card 2" />
</CardGroup>
```
