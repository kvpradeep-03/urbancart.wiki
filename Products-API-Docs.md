## Base URL
```
https://urbancart-w92a.onrender.com/api/
```

---
# Product Related Api's
## Products API
### Request Prefix
```
https://urbancart-w92a.onrender.com/api/
```
### Request
```
GET products/
```

### Response

| Status code | Description |
| -------- | ------- |
| 200 | fetches all products from database |


#### Response Examples
##### 200 Ok
```
{
    "count": 52,
    "next": "http://127.0.0.1:8000/api/products/?page=2",
    "previous": null,
    "results": [
        {
            "id": 1,
            "name": "Campus Sutra",
            "slug": "campus-sutra",
            "thumbnail": "https://res.cloudinary.com/duk8uuptw/image/upload/f_auto,q_auto/v1/products/thumbnails/campus_sustra_thumbnail_jfoz2z",
            "description": "Classic Self Design Spread Collar Casual Shirt",
            "category": "casual shirts",
            "sizes": [
                {
                    "size": {
                        "id": 10,
                        "size": "s"
                    }
                },
                {
                    "size": {
                        "id": 12,
                        "size": "m"
                    }
                },
                {
                    "size": {
                        "id": 35,
                        "size": "l"
                    }
                },
                {
                    "size": {
                        "id": 13,
                        "size": "xl"
                    }
                },
                {
                    "size": {
                        "id": 14,
                        "size": "xxl"
                    }
                }
            ],
            "ratings": 4.4,
            "original_price": 1899,
            "discount_price": 626,
            "discount_percentage": 67,
            "discount_amount": 1273,
            "images": [
                "https://res.cloudinary.com/duk8uuptw/image/upload/f_auto,q_auto/v1/products/images/campus_sustra_img_1_zpae7e",
                "https://res.cloudinary.com/duk8uuptw/image/upload/f_auto,q_auto/v1/products/images/campus_sustra_img_2_mkxibp",
                "https://res.cloudinary.com/duk8uuptw/image/upload/f_auto,q_auto/v1/products/images/campus_sustra_img_3_mkouvf",
                "https://res.cloudinary.com/duk8uuptw/image/upload/f_auto,q_auto/v1/products/images/campus_sustra_img_4_bni0pv"
            ]
        },
 ...
}
```
## FilterProducts API
### Request Prefix
```
https://urbancart-w92a.onrender.com/api/
```
### Request
```
GET products/
```
### Form Data
| Attribute | Description |
| -------- | ------- |
| `category` | Provide any category |
| `price` | Provide a price range |
| `discount` | Provide a discount range |


### Response

| Status code | Description |
| -------- | ------- |
| 200 | Filter all matched products from database |


#### Response Examples
##### 200 Ok
```
{
    "count": 52,
    "next": "http://127.0.0.1:8000/api/products/?page=2",
    "previous": null,
    "results": [
        {
            "id": 1,
            "name": "Campus Sutra",
            "slug": "campus-sutra",
            "thumbnail": "https://res.cloudinary.com/duk8uuptw/image/upload/f_auto,q_auto/v1/products/thumbnails/campus_sustra_thumbnail_jfoz2z",
            "description": "Classic Self Design Spread Collar Casual Shirt",
            "category": "casual shirts",
            "sizes": [
                {
                    "size": {
                        "id": 10,
                        "size": "s"
                    }
                },
                {
                    "size": {
                        "id": 12,
                        "size": "m"
                    }
                },
                {
                    "size": {
                        "id": 35,
                        "size": "l"
                    }
                },
                {
                    "size": {
                        "id": 13,
                        "size": "xl"
                    }
                },
                {
                    "size": {
                        "id": 14,
                        "size": "xxl"
                    }
                }
            ],
            "ratings": 4.4,
            "original_price": 1899,
            "discount_price": 626,
            "discount_percentage": 67,
            "discount_amount": 1273,
            "images": [
                "https://res.cloudinary.com/duk8uuptw/image/upload/f_auto,q_auto/v1/products/images/campus_sustra_img_1_zpae7e",
                "https://res.cloudinary.com/duk8uuptw/image/upload/f_auto,q_auto/v1/products/images/campus_sustra_img_2_mkxibp",
                "https://res.cloudinary.com/duk8uuptw/image/upload/f_auto,q_auto/v1/products/images/campus_sustra_img_3_mkouvf",
                "https://res.cloudinary.com/duk8uuptw/image/upload/f_auto,q_auto/v1/products/images/campus_sustra_img_4_bni0pv"
            ]
        },
 ...
}
```

## ViewProduct API
### Request Prefix
```
https://urbancart-w92a.onrender.com/api/
```
### Request
```
GET products/
```
### Query Params
| Attribute | Description |
| -------- | ------- |
| `slug` | Provide any product slug|
### Note
For this provide only the slug name no need to provide the attribute name `i.e) slug=shirt` 


### Response

| Status code | Description |
| -------- | ------- |
| 200 | Filter all matched products from database |


#### Response Examples
##### 200 Ok
```
{
    "count": 52,
    "next": "http://127.0.0.1:8000/api/products/?page=2",
    "previous": null,
    "results": [
        {
            "id": 1,
            "name": "Campus Sutra",
            "slug": "campus-sutra",
            "thumbnail": "https://res.cloudinary.com/duk8uuptw/image/upload/f_auto,q_auto/v1/products/thumbnails/campus_sustra_thumbnail_jfoz2z",
            "description": "Classic Self Design Spread Collar Casual Shirt",
            "category": "casual shirts",
            "sizes": [
                {
                    "size": {
                        "id": 10,
                        "size": "s"
                    }
                },
                {
                    "size": {
                        "id": 12,
                        "size": "m"
                    }
                },
                {
                    "size": {
                        "id": 35,
                        "size": "l"
                    }
                },
                {
                    "size": {
                        "id": 13,
                        "size": "xl"
                    }
                },
                {
                    "size": {
                        "id": 14,
                        "size": "xxl"
                    }
                }
            ],
            "ratings": 4.4,
            "original_price": 1899,
            "discount_price": 626,
            "discount_percentage": 67,
            "discount_amount": 1273,
            "images": [
                "https://res.cloudinary.com/duk8uuptw/image/upload/f_auto,q_auto/v1/products/images/campus_sustra_img_1_zpae7e",
                "https://res.cloudinary.com/duk8uuptw/image/upload/f_auto,q_auto/v1/products/images/campus_sustra_img_2_mkxibp",
                "https://res.cloudinary.com/duk8uuptw/image/upload/f_auto,q_auto/v1/products/images/campus_sustra_img_3_mkouvf",
                "https://res.cloudinary.com/duk8uuptw/image/upload/f_auto,q_auto/v1/products/images/campus_sustra_img_4_bni0pv"
            ]
        },
 ...
}
```
