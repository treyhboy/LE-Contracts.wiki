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
    "color_hex": "string",
    "border": {
      "color_hex": "string",
    }
  },
  "button": {
    "text": "string",
    "deeplink": "string"
  },
  "bg_color_hex": "string"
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
}
```

## Footer Type
* Image Footer
```json
{
  "url": "string",
  "deeplink": "string",
  "aspect_ratio": "float32",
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
  "item_config":{
    "aspect_ratio": "float"
  }
  "items": [
    {
      "image_url": "string",
      "deeplink": "string",
    },
    {
      "image_url": "string",
      "deeplink": "string",
    }
  ]
}
```
* Image Rail Container
```json
{
    "visible_cards": "int",
    "item_config":{
      "aspect_ratio": "float"
    }
  "items": [
    {
      "image_url": "string",
      "deeplink": "string",
    },
    {
      "image_url": "string",
      "deeplink": "string",
    }
  ]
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
```json
{
    "url": "string",
    "aspect_ratio": "float32",
    "height": "float32",
    "width": "float32",
    "deeplink": "string",
}
```

## Page Level Components
* Cart Strip
* Fab