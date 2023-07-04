# Aggregations Contract

## Aggregation Types
* Product Aggregation
* Image Aggregation
* Offer Aggregation
* Order Aggregation
* Default Aggregation

## Product Aggregation
* ### Default
```json
{
  "collection_id": "string",
  "collection_filters": "string", // {"l1":["123"]}
  "sort": "string", // discount
  "start": "int64",
  "size": "int64",
  "manual_boost_product_ids": [
    "string 1",
    "string 2"
  ],
  "oos_product_visibility": "bool",
  "exclude_combos": "bool"
}
```
* ### Personalized
```json
{
  "sort": "string", // discount
  "variation": "string" // new at your store
}
```

## Image Aggregation
* ### Monetized
```json
{
  "campaign_id": "string",
  "usecase": "string" // feed_campaigns
}
```
* ###  Collection
```json
{
  "collection_ids": ["345345435", "3453454332"] 
}
```
* ### Category
```json
{
  "category_ids": ["1222", "1223"] 
  "critical_product_ids": ["12312312", "923423"] 
}
```
* ### Brands
* ### Stores
* ### Usecases

