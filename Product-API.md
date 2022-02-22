# Product
## Product list
**Endpoint:** 

* **GET** `/product/list/:seachtext`

| Parameter   |Type| Required |  Description  | Example value |
| -|-|-|-|-|
| searchtext |String|required| Search text by Product name|Adidas NMD|

### Response Valid
```json
{
   "status":200,
   "message":"Register Success",
   "products":{
      "searchText": "Adidas NMD"
      "total":1000,
      "totalInPage":2,
      "items":[
         {
            "productId":1,
            "productName":"Adidas NMD",
            "productImage":"https://www.example.com/image/cover/product/1.jpg",
            "priceCurrency":"THB",
            "lowPrice":199,
            "highPrice":299,
            "priceValidUntil":1645429884,
            "province_id":2,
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
            "province_id":1,
            "reviewCount":100,
            "reviewRate":4.5,
            "viewCount":140000
         }
      ]
   }
}
```
### Response Invalid
```json
{ 
    "status": 404,
    "message": "No items in Adidas NMD",
}
```
## Product detail

* **GET** `/product/:id`

| Parameter   |Type| Required |  Description  | Example value |
| -|-|-|-|-|
| id |Number|required| Product id|1|
### Response Valid
```json
{
   "status":200,
   "message":"Register Success",
   "data":{
      "productId":2,
      "productName":"Adidas NMD 2",
      "productDetail":"2 Week Warranty by Seller",
      "productImage":"https://www.example.com/image/cover/product/2/1.jpg",
      "productImageList":[
         "https://www.example.com/image/cover/product/2/1.jpg",
         "https://www.example.com/image/cover/product/2/2.jpg",
         "https://www.example.com/image/cover/product/2/3.jpg",
         "https://www.example.com/image/cover/product/2/4.jpg",
         "https://www.example.com/image/cover/product/2/5.jpg",
         "https://www.example.com/image/cover/product/2/6.jpg",
         "https://www.example.com/image/cover/product/2/7.jpg",
         "https://www.example.com/image/cover/product/2/8.jpg",
         "https://www.example.com/image/cover/product/2/9.jpg",
         "https://www.example.com/image/cover/product/2/10.jpg"
      ],
      "productSize":[
         {
            "id":1,
            "desc":"40"
         },
         {
            "id":2,
            "desc":"42"
         },
         {
            "id":3,
            "desc":"44"
         }
      ],
      "brand":{
         "id":1,
         "name":"Adidas"
      },
      "category":{
         "id":1,
         "name":"สุภาพบุรุษ"
      },
      "priceCurrency":"THB",
      "lowPrice":109,
      "highPrice":199,
      "priceValidUntil":1645479884,
      "province_id":1,
      "reviewCount":100,
      "reviewRate":4.5,
      "viewCount":140000
   }
}
```
### Response Invalid
```json
{ 
    "status": 404,
    "message": "Data not found.",
}
```
