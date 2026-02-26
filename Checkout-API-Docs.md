
## Base URL
```
https://urbancart-w92a.onrender.com/api/
```

---
# Checkout Related Api's
## Place order COD API
### Request Prefix
```
https://urbancart-w92a.onrender.com/api/
```
### Request
```
POST order/place/
```
### Form Data
| Attribute | Description |
| -------- | ------- |
| `shipping_name` | Provide customer's name|
| `shipping_phone` | Provide customer's phone no |
| `shipping_street` | Provide customer's street name |
| `shipping_city` | Provide customer's city |
| `shipping_state` | Provide customer's state |
| `shipping_pincode` | Provide customer's pincode |

### Note
After successful order placement, Order summary e-mail will be sent to the registered mail of a user

### Response
There are three types of responses.
| Status code | Description |
| -------- | ------- |
| 200 | Order placed successfully|
|400| Bad request Format or Not all attributes are available|
|401| Unauthorized |

#### Response Examples
##### 200 Ok
```
{
  "message": "Order placed",
  "order_id": "UC-342CF1"
}
```
##### 400 Bad request
```
{
    "error": "Detailed error response"
}
```
##### 401 Unauthorized
```
{
     "detail": "Authentication credentials were not provided."
}
```

## Razorpay order creation API
### Request Prefix
```
https://urbancart-w92a.onrender.com/api/
```
### Request
```
GET payment/create-order/
```

### Form Data
| Attribute | Description |
| -------- | ------- |
| `shipping_name` | Provide customer's name|
| `shipping_phone` | Provide customer's phone no |
| `shipping_street` | Provide customer's street name |
| `shipping_city` | Provide customer's city |
| `shipping_state` | Provide customer's state |
| `shipping_pincode` | Provide customer's pincode |

### Note
To use Razorpay before that we need to authenticate the client using `RAZORPAY_KEY_ID` and `RAZORPAY_KEY_SECRET`
```# razorpay client
client = razorpay.Client(
    auth=(os.getenv("RAZORPAY_KEY_ID"), os.getenv("RAZORPAY_KEY_SECRET"))
)
```
After successfull authentication we will get client object using that object creat a order like this, For more options and information refer their official documentation.
```
razorpay_order = client.order.create(
    {
        "amount": amount_paisa,
        "currency": "INR", 
        "payment_capture": 1}
)
```

After after this order creation you should pass the `razorpay_order_id` and `key` to the `Razorpay payment verify` endpoint using this `callback_url` for its signature verification

### Response
There are three types of responses.
| Status code | Description |
| -------- | ------- |
| 200 | Order placed successfully|
|400| Bad request Format or Not all attributes are available|
|401| Unauthorized |

#### Response Examples
##### 200 Ok
```
{
    "razorpay_order_id": "order_SKnC3A0DHKjV5w",
    "status": "created",
    "created_at": 1772112869,
    "amount": 671,
    "key": "rzp_test_RnD4UL2KWpotU6",
    "callback_url": "https://urbancart-w92a.onrender.com/api/payment/verify/",
    "email": "demouser@gmail.com",
    "name": "demouser"
}
```
##### 400 Bad request
```
{
    "error": "Detailed error response"
}
```
##### 401 Unauthorized
```
{
     "detail": "Authentication credentials were not provided."
}
```

## Razorpay order verification API
### Request Prefix
```
https://urbancart-w92a.onrender.com/api/
```
### Request
```
GET payment/verify/
```

### Form Data
| Attribute | Description |
| -------- | ------- |
| `shipping_name` | Provide customer's name|
| `shipping_phone` | Provide customer's phone no |
| `shipping_street` | Provide customer's street name |
| `shipping_city` | Provide customer's city |
| `shipping_state` | Provide customer's state |
| `shipping_pincode` | Provide customer's pincode |

### Note
To verify razorpay payment use the client object like below, For more options and information refer their official documentation.
```
client.utility.verify_payment_signature(
    {
        "razorpay_order_id": r_order_id,
        "razorpay_payment_id": r_payment_id,
        "razorpay_signature": r_signature,
    }
)

```
After after this payment signature  verification user will be redirected to order success page.
<br>
An Order summary e-mail will be sent to the registered mail of a user

### Response
There are three types of responses.
| Status code | Description |
| -------- | ------- |
| 200 | Order placed successfully|
|400| Bad request Format or Not all attributes are available|
|401| Unauthorized |

#### Response Examples
##### 200 Ok
```
{
    "message": "Payment Successful",
    "order_id": "order_SKnC3A0DHKjV5w",
    "razorpay_order_id": "order_SKnC3A0DHKjV5w",
    "razorpay_payment_id": "pay_S3PH8So13MhauG",
    "razorpay_signature": "746c8459818f26bac879dea0af18d117fbbaa011a0896b1116da5849904b4df7",
},
```
##### 400 Bad request
```
{
    "error": "Payment Verification Failed",
    "details": "signature_mismatch",
    "razorpay_order_id": "None",
    "razorpay_payment_id": "None",
    "razorpay_signature": "None",
    "generated_signature": "a78c2201f7856d3b2e4bcc4fb462f032e793efeec7620c22e77d5ba5172e8527"
}
```
##### 401 Unauthorized
```
{
     "detail": "Authentication credentials were not provided."
}
```

## Order Success API
### Request Prefix
```
https://urbancart-w92a.onrender.com/api/
```
### Request
```
GET order/details/
```

### Query Params
| Attribute | Description |
| -------- | ------- |
| `order_id` | UC-342CF1|

### Note
For this provide only the `Order_id` no need to provide the attribute name i.e) order_id=Uc-342CF1

### Response
There are three types of responses.
| Status code | Description |
| -------- | ------- |
| 200 | Order placed successfully|
|404| Invalid order_id|
|401| Unauthorized |

#### Response Examples
##### 200 Ok
```
{
    "order_id": "UC-342CF1",
    "order_date": "25-02-2026 10:23 AM",
    "payment_method": "Cash on Delivery",
    "payment_status": "pending",
    "payment_id": "-",
    "total_amount": 11741,
    "address": {
        "name": "pradeep",
        "phone": "1234567890",
        "street": "mars third street",
        "city": "madurai",
        "state": "tamil nadu",
        "pincode": "601009"
    },
    "items": [
        {
            "product": 30036,
            "quantity": 1,
            "price": "11741.00",
            "size": null,
            "thumbnail": "https://res.cloudinary.com/duk8uuptw/image/upload/f_auto,q_auto/v1/products/thumbnails/Tommy-Hilfiger-watch-type1-img-1_imfxcc"
        }
    ]
}
```
##### 404 Not found
```
{
    "detail": "No Order matches the given query."
}
```
##### 401 Unauthorized
```
{
     "detail": "Authentication credentials were not provided."
}
```
