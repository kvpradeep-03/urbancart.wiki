## Base URL
```
https://urbancart-w92a.onrender.com/api/
```

---
# Cart Related Api's
## Cart API
### Request Prefix
```
https://urbancart-w92a.onrender.com/api/
```
### Request
```
GET cart/
```

### Note
Here this endpoint automaticaly fetches specific user's cart based on the authenticated user's request object


### Response
There are two types of responses.
| Status code | Description |
| -------- | ------- |
| 200 | User cart is successfully fetched|
|401| Unauthorized |

#### Response Examples
##### 200 Ok
```
{
    "id": 120007,
    "items": [
        {
            "id": 1260001,
            "product": {
                "id": 30036,
                "name": "Tommy Hilfiger",
                "description": "Men Navy Blue Dial & Bracelet Style Straps Mason Analogue Watch TH1791789W",
                "thumbnail": "https://res.cloudinary.com/duk8uuptw/image/upload/f_auto,q_auto/v1/products/thumbnails/Tommy-Hilfiger-watch-type1-img-1_imfxcc",
                "discount_percentage": 43,
                "discount_price": 11741,
                "original_price": 20599
            },
            "selected_size": null,
            "quantity": 1,
            "total_price": 11741
        }
    ],
    "total_items": 1,
    "total_mrp": 20599,
    "total_discount": 8858,
    "total_price": 11741
}
```
##### 401 Unauthorized
```
{
     "detail": "Authentication credentials were not provided."
}
```
## AddToCart API
### Request Prefix
```
https://urbancart-w92a.onrender.com/api/
```
### Request
```
POST cart/add/
```
### Form Data
| Attribute | Description |
| -------- | ------- |
| `product_id` | Provide product id |
| `selected_size` | Provide product size id if applicable |
### Response
There are three types of responses.
| Status code | Description |
| -------- | ------- |
| 200 | Successfully added to cart|
|401| Unauthorized |
|404| Invalid/False data is provided |

#### Response Examples
##### 200 Ok
```
{
    "message": "Added to cart"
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
    "detail": "No ProductSize matches the given query."
}
```
## Update Product Qty in Cart API
### Request Prefix
```
https://urbancart-w92a.onrender.com/api/
```
### Request
```
POST cart/update/
```
### Query Params
| Attribute | Description |
| -------- | ------- |
| `product_id` | Provide product id |
### Note
For this Query params provide only the product id no need to provide the attribute name `i.e) product_id=2` 
### Form Data
| Attribute | Description |
| -------- | ------- |
| `product_id` | Provide product id |
| `selected_size` | Provide product size id if applicable |

### Response
There are three types of responses.
| Status code | Description |
| -------- | ------- |
| 200 | Successfully added to cart|
|401| Unauthorized |
|404| Invalid/False data is provided |

#### Response Examples
##### 200 Ok
```
{
    "message": "Updated product qty"
}

```
##### 401 Unauthorized
```
{
     "detail": "Authentication credentials were not provided."
}
```
##### 404 Not found
```
{
    "detail": "No CartItem matches the given query."
}
```
## Remove Product in Cart API
### Request Prefix
```
https://urbancart-w92a.onrender.com/api/
```
### Request
```
DELETE cart/remove/
```
### Query Params
| Attribute | Description |
| -------- | ------- |
| `product_id` | Provide product id |
### Note
For this Query params provide only the product id no need to provide the attribute name `i.e) product_id=2` 

### Response
There are three types of responses.
| Status code | Description |
| -------- | ------- |
| 200 | Product Successfully removed from cart|
|401| Unauthorized |
|404| Invalid/False data is provided |

#### Response Examples
##### 200 Ok
```
{
    "message": "Product removed"
}

```
##### 401 Unauthorized
```
{
     "detail": "Authentication credentials were not provided."
}
```
##### 404 Not found
```
{
    "detail": "No CartItem matches the given query."
}
```
## Clear Cart API
### Request Prefix
```
https://urbancart-w92a.onrender.com/api/
```
### Request
```
DELETE cart/remove/
```

### Response
There are three types of responses.
| Status code | Description |
| -------- | ------- |
| 200 | Cart cleared succesfully|
|401| Unauthorized |


#### Response Examples
##### 200 Ok
```
{
    "message": "Cart cleared"
}

```
##### 401 Unauthorized
```
{
     "detail": "Authentication credentials were not provided."
}
```

