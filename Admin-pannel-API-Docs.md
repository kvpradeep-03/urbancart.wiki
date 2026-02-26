## Base URL
```
https://urbancart-w92a.onrender.com/api/
```

---
## NOTE
 - All the following CRUDE operation for this admin pannel endpoints are works only with `AdminCredentials`
## Create Product API
### Request Prefix
```
https://urbancart-w92a.onrender.com/api/
```
### Request
```
POST admin/createProduct/
```

### Form Data
| Attribute | Description |
| -------- | ------- |
| `name` | Provide name of the product |
| `description` | Provide description of the product |
| `category` | Provide category of the product |
| `rating` | Provide rating f the product out of F which can be decimal |
| `size` | Provide size of the product whjci can be char, int |
| `gender` | Provide gender of the product |
| `thumbnail`| Upload thumbnail picture of the product |
| `original_price` | Provide original price of the product |
| `discount_percentage` | Provide discount percentage of the product |
| `images` | Provide product image 1 |
| `images`| Provide product image 2 |
| `images` | Provide product image 3|
| `images` | Provide product image 4|

### Note
 - The products `discounted_price` will be automatically calculated based on the `discount_percentage` from the `original_price` no need any hard coading stuff.
 - `image` fields are optional it can be max 4 images per product
### Response
There are three types of responses.
| Status code | Description |
| -------- | ------- |
| 201 | product created successfully|
|404| Errors due to invalid form datas|
|401| Unauthorized |

#### Response Examples
##### 201 Ok
```
{
    "message": "Product created successfully", 
    "product_id": 98
}
```
##### 404 Not found
```
{
    "detail": A Detailed error response
}
```
##### 401 Unauthorized
```
{
     "detail": "Authentication credentials were not provided."
}
```
## Edit Product API
### Request Prefix
```
https://urbancart-w92a.onrender.com/api/
```
### Request
```
PATCH admin/editProduct/
```
### Query Params
| Attribute | Description |
| -------- | ------- |
|`product_id` | 13|

### Note
For this provide only the `product_id` no need to provide the attribute name i.e) product_id=13

### Form Data
| Attribute | Description |
| -------- | ------- |
| `name` | Provide name of the product |
| `description` | Provide description of the product |
| `category` | Provide category of the product |
| `rating` | Provide rating f the product out of F which can be decimal |
| `size` | Provide size of the product whjci can be char, int |
| `gender` | Provide gender of the product |
| `thumbnail`| Upload thumbnail picture of the product |
| `original_price` | Provide original price of the product |
| `discount_percentage` | Provide discount percentage of the product |
| `images` | Provide product image 1 |
| `images`| Provide product image 2 |
| `images` | Provide product image 3|
| `images` | Provide product image 4|

### Note
 - Here only provide the changes that you need, No need to provide the entire data again for a change 
### Response
There are three types of responses.
| Status code | Description |
| -------- | ------- |
| 200 | product updated successfully|
|404| Errors due to invalid form datas|
|401| Unauthorized |

#### Response Examples
##### 200 Ok
```
{
    "message": "Product updated successfully"
}
```
##### 404 Not found
```
{
    "detail": A Detailed error response
}
```
##### 401 Unauthorized
```
{
     "detail": "Authentication credentials were not provided."
}
```
## Delete Product API
### Request Prefix
```
https://urbancart-w92a.onrender.com/api/
```
### Request
```
DELETE admin/deleteProduct/
```
### Query Params
| Attribute | Description |
| -------- | ------- |
|`product_id` | 13|

### Note
For this provide only the `product_id` no need to provide the attribute name i.e) product_id=13
 
### Response
There are three types of responses.
| Status code | Description |
| -------- | ------- |
| 200 | product deleted successfully|
|404| Errors due to invalid form datas|
|401| Unauthorized |

#### Response Examples
##### 200 Ok
```
{
    "message": "Product deleted"
}
```
##### 404 Not found
```
{
    "detail": Product Not Found
}
```
##### 401 Unauthorized
```
{
     "detail": "Authentication credentials were not provided."
}
```
## Admin Dashboard Status API
### Request Prefix
```
https://urbancart-w92a.onrender.com/api/
```
### Request
```
GET admin/adminDashboardStats/
```
### Note
This endpoint shows status like **Total orders**, **Total sales**, **Pending products**, **Shipped products**, **delivered products** and **Canceled products**
 
### Response
There are two types of responses.
| Status code | Description |
| -------- | ------- |
| 200 | product deleted successfully|
|401| Unauthorized |

#### Response Examples
##### 200 Ok
```
{
    "message": {
        "total_orders": 102,
        "total_sales": 357191,
        "pending": 101,
        "shipped": 0,
        "delivered": 1,
        "cancelled": 0
    }
}
```

##### 401 Unauthorized
```
{
     "detail": "Authentication credentials were not provided."
}
```
## Order Details API
### Request Prefix
```
https://urbancart-w92a.onrender.com/api/
```
### Request
```
GET admin/orderDetailsList/
```
### Note
This endpoint shows Total number of orders thats been placed.
 
### Response
There are two types of responses.
| Status code | Description |
| -------- | ------- |
| 200 | product deleted successfully|
|401| Unauthorized |

#### Response Examples
##### 200 Ok
```
{
"orders": [
        {
            "order_id": "UC-342CF1",
            "username": "pradeepclg",
            "email": "prad21ec111@rmkcet.ac.in",
            "status": "pending",
            "items": [
                {
                    "product_name": "Tommy Hilfiger",
                    "thumbnail": "https://res.cloudinary.com/duk8uuptw/image/upload/v1/media/products/thumbnails/Tommy-Hilfiger-watch-type1-img-1_imfxcc",
                    "quantity": 1,
                    "price": 11741.0,
                    "line_total": 11741.0
                }
            ],
            "total_amount": 11741,
            "date": "25-02-2026 03:53 PM"
        },
        {
            "order_id": "UC-0D1E51",
            "username": "pradeep@3666",
            "email": "thechronicles5555@gmail.com",
            "status": "pending",
            "items": [
                {
                    "product_name": "LOreal Glycolic Bright",
                    "thumbnail": "https://res.cloudinary.com/duk8uuptw/image/upload/v1/media/products/thumbnails/loreal_glycolic_bright_thumbnail_huzl1j",
                    "quantity": 2,
                    "price": 415.0,
                    "line_total": 830.0
                },
                ]
            "total_amount": 830,
            "date": "04-02-2026 04:12 PM"
        }
      }
...   
]
}
```

##### 401 Unauthorized
```
{
     "detail": "Authentication credentials were not provided."
}
```
## Update Order Status API
### Request Prefix
```
https://urbancart-w92a.onrender.com/api/
```
### Request
```
POST admin/updateOrderStatus/
```
### Note
 - This endpoint Updates the Delivery status of the order like **Pending**, **Shipped**, **Delivered**, **Canceled**.
 - After successful order updation the updated Order Status will be sent as a email notification for the user.

### Form Data
| Attribute | Description |
| -------- | ------- |
| order_id | Provide order id|
| status| Provide current status of the product |
| 404 | Order not found | 

### Response
There are four types of responses.
| Status code | Description |
| -------- | ------- |
| 200 | product deleted successfully|
|400| Providing invalid datas |
|401| Unauthorized |
| 404 | Order not found | 

#### Response Examples
##### 200 Ok
```
{
    "message": "Order status updated sucessfully"
}

```
##### 400 Bad Request
```
{
     "error": "Invalid status"
}
```
##### 401 Unauthorized
```
{
     "detail": "Authentication credentials were not provided."
}
```
##### 404 Not Found
```
{
     "detail": "Order Not Found"
}
```
