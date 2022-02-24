# search_product
### /product/search?q={keyword}
##### Input
```
-
```
##### Output
```json
{
    "products": [
        {
            "id": 10001,
            "name": "Adidas NMD R1 PK Japan",
            "price": 15000,
            "discount": 14,
            "imageUrl": "http://image.com/1"
        },
        {
            "id": 10002,
            "name": "Adidas NMD R1 Color Black",
            "price": 12000,
            "discount": 33,
            "imageUrl": "http://image.com/2"
        },
        {
            "id": 10003,
            "name": "NMD Sneakers Fashion",
            "price": 1900,
            "discount": 79,
            "imageUrl": ""
        }
    ],
    "total": 3
}
```

***

# get_product
### /product/{productId}
##### Input
```
-
```
##### Output
```json
{
    "id": 10002,
    "name": "Adidas NMD R1 Color Black",
    "price": 12000,
    "discount": 33,
    "description": "สวมใส่สบาย",
    "images": [
        "http://image.com/2",
        "http://image.com/3"
    ]
}
```

***

# add_basket
### /basket
##### Input
```json
{
    "userId": 20001,
    "productId":10002,
    "quantity": 1
}
```
##### Output
```json
{
    "basketId": 1,
    "message": "Update success"
}
```

***

# get_basket
### /basket/{userId}
##### Input
```
-
```
##### Output
```json
{
    "totalPrice": 12000,
    "products": [
        {
            "basketId": 1,
            "productId": 10002,
            "productName": "Adidas NMD R1 Color Black",
            "price": 12000,
            "quantity": 1
        }
    ]
}
```

***

# get_address
### /address/{userId}
##### Input
```
-
```
##### Output
```json
{
    "id": 1,
    "email": "johnj345@test.com",
    "address": "123/4",
    "zipcode": "10234",
    "district": "Rama X",
    "province": "Bangkok",
    "mobileNumber": "0987654321",
    "default": true
}
```

***

# checkout
### /checkout
##### Input
```json
{
    "userId": 20001,
    "paymentId": 30002,
    "items": [
        {
            "basketId": 1
        }
    ]
}
```
##### Output
```json
{
    "orderId": 1,
    "message": "Update success"
}
```

***

# order_summary
### /order/summary/{orderId}
##### Input
```
-
```
##### Output
```json
{
    "id": 1,
    "userId": 20001,
    "paymentId": 30002,
    "invoiceNumber": 2,
    "totalPrice": 12000,
    "orderDate": "2022-02-24T12:41:43.545+00:00",
    "paidDate": null,
    "paymentExpireDate": null
}
```