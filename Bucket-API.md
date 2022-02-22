
# Bucket
## Add Item to Bucket

* **POST** `/bucket/add`

### Request Body
```json
{
   "productId":1
}
```

| Parameter   |Type| Required |  Description  | Example value |
| -|-|-|-|-|
| productId |Number|required| Product ID|1|

### Response Valid
```json
{ 
    "status": 200,
    "message": "Add to Bucket Success",
    "bucketId": 1
    "createdAt": 1645429884,
    "updatedAt": 1645429884
}
```
### Response Invalid
```json
{ 
    "status": 500,
    "message": "Can't add item to bucket",
}
```

## Get Item list from Bucket

* **GET** `/bucket/:bucketId`

| Parameter   |Type| Required |  Description  | Example value |
| -|-|-|-|-|
| bucketId |Number|required| Bucket ID|1|

### Response Valid
```json
{
   "status":200,
   "message":"Get Bucket List Success",
   "bucket":{
      "bucketId":1,
      "total":2,
      "items":[
         {
            "productId":1,
            "productName":"Adidas NMD",
            "productImage":"https://www.example.com/image/cover/product/1.jpg",
            "priceCurrency":"THB",
            "lowPrice":199,
            "highPrice":299,
            "priceValidUntil":1645429884,
            "provinceId":2,
            "reviewCount":2,
            "reviewRate":4.4,
            "viewCount":40000
         },
         {
            "productId":2,
            "productName":"Adidas NMD 2",
            "productImage":"https://www.example.com/image/cover/product/2.jpg",
            "priceCurrency":"THB",
            "lowPrice":109,
            "highPrice":199,
            "priceValidUntil":1645479884,
            "provinceId":1,
            "reviewCount":100,
            "reviewRate":4.5,
            "viewCount":140000
         }
      ]
   },
   "createdAt":1645429884,
   "updatedAt":1645429884
}
```
### Response Invalid
```json
{ 
    "status": 404,
    "message": "Bucket id 1 not found.",
}
```

## Update Item in Bucket
* **PUT** `/bucket/:bucketId`
### Request Body
```json
{
   "productId":2
}
```
### Response Valid
```json
{ 
    "status": 200,
    "message": "Add productId: 2 from bucketId 1 Success",
}
```
### Response Invalid
```json
{ 
    "status": 500,
    "message": "Can't add item to bucketId 1",
}
```

## Delete Item from Bucket
* **DELETE** `/bucket/delete`
### Request Body
```json
{
   "productId":1
   "bucketId":1
}
```
### Response Valid
```json
{ 
    "status": 200,
    "message": "Delete productId: 1 from bucketId 1 Success",
}
```
### Response Invalid
```json
{ 
    "status": 500,
    "message": "Can't delete productId: 1 from bucketId 1",
}
```