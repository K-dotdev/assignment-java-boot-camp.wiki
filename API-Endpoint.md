# Member
## Sign up

**Endpoint:** 

* **POST** `/register`

### Request Body
```json
{
  "email": "user@example.com",
  "name": "Mr. Example Like",
  "address": "123 Soi Test 12 Test Road Bangrak",
  "postalCode": "10190",
  "distinct": "Bangrak",
  "province_id": "1",
  "mobile": "811234567"
}
```

| Parameter   |Type| Required |  Description  | Example value |
| -|-|-|-|-|
| firstname|String|required|First name|Lisa|
| lastname|String|required|Last name|Blackpink|

### Response Valid
```json
{ 
    "status": 200,
    "message": "Register Success",
}
```
### Response Invalid
```json
{ 
    "status": 500,
    "message": "Can't register user",
}
```

## Sign in 
### Response Valid
```json
{ 
    "status": 200,
    "message": "Register Success",
}
```
### Response Invalid
```json
{ 
    "status": 500,
    "message": "Can't register user",
}
```

# Product
## Product list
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
            "priceValidUntil":1645429884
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
            "priceValidUntil":1645479884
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
### Response Valid
```json
{ 
    "status": 200,
    "message": "Register Success",
}
```
### Response Invalid
```json
{ 
    "status": 500,
    "message": "Can't register user",
}
```

# Bucket
## Add Item to Bucket
### Response Valid
```json
{ 
    "status": 200,
    "message": "Register Success",
}
```
### Response Invalid
```json
{ 
    "status": 500,
    "message": "Can't register user",
}
```
## Delete Item to Bucket
### Response Valid
```json
{ 
    "status": 200,
    "message": "Register Success",
}
```
### Response Invalid
```json
{ 
    "status": 500,
    "message": "Can't register user",
}
```
## Checkout
### Response Valid
```json
{ 
    "status": 200,
    "message": "Register Success",
}
```
### Response Invalid
```json
{ 
    "status": 500,
    "message": "Can't register user",
}
```

# Payment
## Payment
### Response Valid
```json
{ 
    "status": 200,
    "message": "Register Success",
}
```
### Response Invalid
```json
{ 
    "status": 500,
    "message": "Can't register user",
}
```
## Payment Channel
### Response Valid
```json
{ 
    "status": 200,
    "message": "Register Success",
}
```
### Response Invalid
```json
{ 
    "status": 500,
    "message": "Can't register user",
}
```
## Summary
### Response Valid
```json
{ 
    "status": 200,
    "message": "Register Success",
}
```
### Response Invalid
```json
{ 
    "status": 500,
    "message": "Can't register user",
}
```