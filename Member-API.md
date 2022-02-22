# Member
## Member Address
* **POST** `/payment/shipping`

### Request Body
```json
{
   "email":"user@example.com",
   "name":"Mr. Example Like",
   "address":"123 Soi Test 12 Test Road Bangrak",
   "postalCode":"10190",
   "distinct":"Bangrak",
   "province_id":"1",
   "mobile":"811234567",
   "isTax":1
}
```
### Response Valid
```json
{ 
    "status": 200,
    "message": "Add Shipping Success",
    "addressId": 1
}
```
### Response Invalid
```json
{ 
    "status": 500,
    "message": "Can't add Shipping info",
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
