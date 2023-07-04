# Component Contracts

## Components Types
* Header Type
* Footer Type
* Container Type
* Page Level Components
* Default Type


## Header Type
* Text Header
```json
{
  "title": {
    "text": "string",
    "color_hex": "string"
  },
  "subtitle": {
    "text": "string",
    "color_hex": "string"
  },
  "image": {
    "url": "string",
    "aspect_ratio": "float32",
    "height": "float32",
    "width": "float32",
    "border": {
      "color_hex": "string",
      "width": "float32"
    },
    "color_hex": "string",
    "is_rounded": "bool"
  },
  "button": {
    "text": "string",
    "deeplink": "string"
  },
  "bg_color_hex": "string",
  "deeplink": "string",
  "tag": "string",
  "is_sponsored": "bool",
  "brand_name": "string"
}
```
* Lottie Header
```json
{
  "lottie": {
    "url": "string",
    "aspect_ratio": "float32",
    "repeat_count": "int",
    "placeholder_image_url": "string"
  },
  "bg_color_hex": "string",
  "deeplink": "string"
}
```
* Image Header
```json
{
  "url": "string",
  "deeplink": "string",
  "aspect_ratio": "float32",
  "height": "float32",
  "width": "float32",
  "border": {
    "color_hex": "string",
    "width": "float32"
  },
  "color_hex": "string"
}
```

## Footer Type
* Image Footer
```json
{
  "url": "string",
  "deeplink": "string",
  "aspect_ratio": "float32",
  "height": "float32",
  "width": "float32",
  "border": {
    "color_hex": "string",
    "width": "float32"
  },
  "color_hex": "string"
}
```
* Text Footer
```json
{
  "title": {
    "text": "string",
    "color_hex": "string"
  },
  "deeplink": "string",
  "bg_color_hex": "string"
}
```

## Container Type
* Image Grid Container
```json
{
  "bg_color_hex": "string",
  "theme": "string",
  "column_count": "int",
  "deeplink": "string",
  "items": [
    {
      "wide_image_url": "string",
      "narrow_image_url": "string",
      "aspect_ratio": "float",
      "deeplink": "string",
      "bg_color_hex": "string"
    },
    {
      "wide_image_url": "string",
      "narrow_image_url": "string",
      "aspect_ratio": "float",
      "deeplink": "string",
      "bg_color_hex": "string"
    }
  ]
}
```
* Image Rail Container
```json
{
    "visible_cards": "int",
    "aspect_ratio": "int",
}
```
* Product Shelf Container

## Component Type
* Product Rail Container
```json
{
    "deeplink": "string",
    "bg_color": "string",
    "campaign_id": "string",
    "collection_id": "string",
    "max_count": "string",
}
```
* Carousel Component
* Image Component

## Page Level Components
* Cart Strip
* Fab