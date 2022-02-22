
# Payment
## Payment Confirm
* **POST** `/payment/checkout`

### Request Body
```json
{
   "bucketId":1,
   "addressId":1,
   "paymentInfo":{
      "channel":1,
      "channelInfo":{
         "cardId":12345678910,
         "cardName":"Example TestAssign",
         "expiredMonth":7,
         "expiredYear":2025,
         "ccv":135
      }
   }
}
```
### Response Valid
```json
{ 
    "status": 200,
    "message": "Purchase Success",
    "invoiceId": 1,
    "createdAt": 1645429884
}
```
### Response Invalid
```json
{ 
    "status": 500,
    "message": "Can't purchase",
}
```

## Invoice Summary
* **GET** `/payment/invoice/:invoiceId`

### Response Valid
```json
{
   "status":200,
   "message":"Get Invoice Success",
   "invoice":{
      "invoiceId":1,
      "barcode":835123456789,
      "transactionDate":1645408284,
      "expiredDate":1645494684,
      "addressId":1,
      "name":"Example Testassign",
      "bucketId":1,
      "totalAmount":123,
      "priceCurrency":"THB"
   }
}
```
### Response Invalid
```json
{ 
    "status": 500,
    "message": "Can't purchase",
}
```