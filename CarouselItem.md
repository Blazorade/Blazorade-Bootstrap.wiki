CarouselItem Component
======================

The CarouselItem component is used to produce one slide for a [`Carousel`](Carousel) component.


Parameters
----------

|Name|Type|Description|
|----|----|-----------|
|CaptionBackgroundColor|[NamedColor?](NamedColor)|The background colour for the caption of the slide.|
|CaptionTextColor|[NamedColor?](NamedColor)|The text colour for the caption.|
|CaptionHeading|string|The heading text of the caption.|
|CaptionHeadingTemplate|RenderFragment&lt;string&gt;|The template that allows you to completely customize the caption heading. The context variable contains the value specified in `CaptionHeading`.|
|CaptionBody|string|The body text of the caption.|
|CaptionBodyTemplate|RenderFragment&lt;string&gt;|Allows you to fully customize the caption body. The context variable contains the value specified in `CaptionBody`.|
|CustomCaptionBackgroundColor|string|The custom background colour to use on the caption. Can be any value that can be specified on the `background-color` CSS style.|
|ImageUrl|string|The URL to the image to show in the slide, if you want to show an image.|
|ImageScaling|[ImageScaleMode](ImageScaleMode)||
|MinHeight|string||


Examples
--------
See the [Carousel](Carousel) component for examples including the `CarouselItem` component.