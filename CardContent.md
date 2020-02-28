CardContent component
=====================

Represents the main content of a [`Card`](Card) component. Acts as a wrapper for the [`CardBody`](CardBody) and [`CardImage`](CardImage) components.


Inheritance
-----------
CardContent : [`BootstrapComponentBase`](BootstrapComponentBase)


Parameters
----------
|Name|Type|Description|
|----|----|-----------|
|BodyTemplate|RenderFragment|Allows you to customize how the body is rendered. Consider using the [`CardBody`](CardBody) component.|
|ImagePosition|[CardImagePosition](CardImagePosition)|Allows you to specify how the image in the card is positioned. Defaults to [`CardImagePosition.Top`](CardImagePosition).|
|ImageTemplate|RenderFragment|Allows you to customize how the image in the card is rendered. Consider using the [`CardImage`](CardImage) component.|
|ImageUrl|string|The URL to the image to show in the card. If not specified, only the body will be rendered in the card.|
