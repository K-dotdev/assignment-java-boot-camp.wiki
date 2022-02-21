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