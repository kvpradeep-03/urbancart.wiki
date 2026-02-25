## Base URL
```
https://urbancart-w92a.onrender.com/api/
```

---

# User Account Related Api's
## Signup API
### Request Prefix
```
https://urbancart-w92a.onrender.com/api/
```

### Request
```
POST /auth/register/
```
### Form Data

| Attribute | Description |
| -------- | ------- |
| `username` | Any username are allowed, That should be in 8 to 16 characters|
| `email` | An onboarding mail will be sent to registering mail id. Must be valid one |
| `phone` | Any valid 10 digit phone number |
| `password` | Any password greater than 8 characters, at least one uppercase, one lowercase, one special character and one number  |

### Response
There are two types of responses.
| Status code | Description |
| -------- | ------- |
| 201 | Signup success and onbording email sent |
| 400 | Bad request Format or Not all attributes are available |

#### Response Examples
##### 201 created
```
{
    "message": "User registered successfully.",
    "email_response": "Welcome email sent successfully. Message ID: <202602250611.80096153591@smtp-relay.mailin.fr>",
    "user_id": 240040
}
```
##### 400 Bad Request
```
{
    "error": "Detailed error response"
}
```
### Note
During signup, a onboarding email is sent to the user, which is basically an account setup process

## Login API
### Request Prefix
```
https://urbancart-w92a.onrender.com/api/
```
### Request
```
POST /auth/login/
```
### Form Data
| Attribute | Description |
| -------- | ------- |
| `email` | Email of the registered user |
| `password` | Password provided by the user |

### Response
There are three types of responses.
| Status code | Description |
| -------- | ------- |
| 200 | Login Ok, Basic user data will be returned|
| 400 | Bad request format or not all attributes are provided. |
| 401 | Unauthorized |
### Note
The `access_token` and `refresh_token` are setted as `HttpOnly cookie`.
An HttpOnly cookie is a security flag added to HTTP response headers that prevents client-side scripts (like JavaScript) from accessing the cookie via document.cookie. It mitigates Cross-Site Scripting (XSS) attacks by ensuring only the server can read the cookie, protecting sensitive session data


#### Response Examples
##### 200 Ok
```
{
    "message": "Login successful",
    "user": {
        "id": 240040,
        "email": "demouser@gmail.com,
        "username": "demouser"
    }
}
```
##### 400 Bad Request
```
{
    "error": "Detailed error response"
}
```
##### 401 Unauthorized
```
{
    "detail": "Invalid credentials"
}
```
## Refresh Access API
### Request Prefix
```
https://urbancart-w92a.onrender.com/api/
```
### Request
```
POST /auth/refresh/
```

### Response
There are three types of responses.
| Status code | Description |
| -------- | ------- |
| 200 | Refresh access is successful |
| 400 | Bad request format or not all attributes are provided. |
| 401 | Unauthorized |
### Note
After successfull refresh the `access_token` and `refresh_token` are setted as `HttpOnly cookie`.

#### Response Examples
##### 200 Ok
```
{
    "message": "Refresh success",
}
```
##### 400
```
{
    "error": "Bad request"
}
```
##### 401 Unauthorized
```
{
    "detail": "Refresh token not provided in cookies."
}
```
## Logout API
### Request Prefix
```
https://user-management.zeal.wtf/api/
```
### Request
```
POST /auth/logout/
```

### Response
There are two types of responses.
| Status code | Description |
| -------- | ------- |
| 200 | user successfully logged out by removing HttpOnly cookies on header |
| 401 | Unauthorized |

#### Response Examples
##### 200 Ok
```
{
    "message": "Logout Success"
}
```
##### 401 Unauthorized
```
{
    "detail": "Authentication credentials were not provided."
}
```
## UserAccountDetails API
### Request Prefix
```
https://urbancart-w92a.onrender.com/api/
```
### Request
```
GET /auth/user/
```

### Response
There are two types of responses.
| Status code | Description |
| -------- | ------- |
| 200 |Retrieves the details of the currently authenticated user. Requires cookies in the headers |
| 401 | Unauthorized |

#### Response Examples
##### 200 Ok
```
{
    "user": {
        "id": 240040,
        "username": "demouser",
        "email": "demouser@gmail.com",
        "city": null,
        "state": null,
        "address": null,
        "phone": "1234567890",
        "is_seller": false,
        "first_name": "",
        "last_name": ""
    },
    "cart": {
        "id": 120007,
        "items": [],
        "total_items": 0,
        "total_mrp": 0,
        "total_discount": 0,
        "total_price": 0
    },
    "orders": []
}
```
##### 401 Unauthorized
```
{
    "detail": "Authentication credentials were not provided."
}
```
## Edit UserDetails API
### Request Prefix
```
https://urbancart-w92a.onrender.com/api/
```
### Request
```
PATCH /auth/user/
```
### Form Data
| Attribute | Description |
| -------- | ------- |
| `username` | Any username are allowed, That should be in 8 to 16 characters |
| `email` | A valid e-mail address |
| `city` | city name |
| `state` | state name |
| `address` | A detailed address |
| `phone` | A valid 10 digit phone number |
| `first_name`| first name, Only text is allowed |
| `lastname` | last name, Only text is allowed |


### Response
There are two types of responses.
| Status code | Description |
| -------- | ------- |
| 200 |If profile was updated succesfully |
| 400 | A detailed error response |

#### Response Examples
##### 200 Ok
```
{
"message": "Profile updated successfully"
}
```
##### 400 Bad request
```
{
    "error": "Detailed error response."
}
```
## Orders API
### Request Prefix
```
https://urbancart-w92a.onrender.com/api/
```
### Request
```
POST /orders/
```
### Response
There are two types of responses.
| Status code | Description |
| -------- | ------- |
| 200 | Returns a list of ordered items |
| 401 | Unauthorized |

#### Response Examples
##### 200 Ok
```
[
    {
        "id": 1590060,
        "order_id": "UC-342CF1",
        "order_date": "2026-02-25T10:23:18.387665Z",
        "status": "pending",
        "total_amount": 11741,
        "items": [
            {
                "id": 990001,
                "product": {
                    "id": 30036,
                    "name": "Tommy Hilfiger",
                    "description": "Men Navy Blue Dial & Bracelet Style Straps Mason Analogue Watch TH1791789W",
                    "thumbnail": "https://res.cloudinary.com/duk8uuptw/image/upload/f_auto,q_auto/v1/products/thumbnails/Tommy-Hilfiger-watch-type1-img-1_imfxcc",
                    "discount_percentage": 43,
                    "discount_price": 11741,
                    "original_price": 20599
                },
                "quantity": 1,
                "size": null,
                "price": "11741.00"
            }
        ]
    }
]
```
##### 401 Unauthorized
```
{
     "detail": "Authentication credentials were not provided."
}
```
## Password Reset API
### Request Prefix
```
https://urbancart-w92a.onrender.com/api/
```
### Request
```
POST auth/reset-password/
```
### Form Data
| Attribute | Description |
| -------- | ------- |
| `email` | A valid e-mail address |
### Note
This endpoint takes an email address and sends a password reset link containing a encoded `uid` and `token` to the mail. And this token will get expired in 2hrs.

### Response
There are two types of responses.
| Status code | Description |
| -------- | ------- |
| 200 | Sends password reset link via email |
| 401 | Unauthorized |

#### Response Examples
##### 200 Ok
```
{
    "message": "If a matching account was found, a password reset email has been sent."
}
```
##### 401 Unauthorized
```
{
     "detail": "Authentication credentials were not provided."
}
```
## Password Reset confirmation API
### Request Prefix
```
https://urbancart-w92a.onrender.com/api/
```
### Request
```
POST auth/confirm/
```
### Form Data
| Attribute | Description |
| -------- | ------- |
| `uid` | encoded uid from the reset url |
| `token` | encoded token from the reset url |
| `new_password` | new password |
| `confirm_new_password` | confirm new password |
### Note
 - This endpoint Confirms the password reset using uid and token which is decoded from the reset link url , and sets the new password.
 - The reset link will be like this `https://urbancart-w92a.onrender.com/reset-password/MjQwMDQw/d4jy1g-31312204179249be56213a927dedf987/` <br>
 - Here `/MjQwMDQw/` is the encoded `uid` and `/d4jy1g-31312204179249be56213a927dedf987/` is the encoded `token`
 - If the password reset link used once it cannot be used again.
 

### Response
There are two types of responses.
| Status code | Description |
| -------- | ------- |
| 200 | Sends password reset link via email |
| 400 | A detailed error respose |

#### Response Examples
##### 200 Ok
```
{
    "message": "Password has been successfully reset. Please log in with your new password."
}
```
##### 400 Bad request
```
{
    "error": "Detailed error response."
}
```
## Delete Account API
### Request Prefix
```
https://urbancart-w92a.onrender.com/api/
```
### Request
```
DELETE auth/delete-account/
```
### Note
   - This API endpoint for an authenticated user to delete their own account.
   Requires a valid `JWT Access Token` in the `Authorization header`.
   - After successfull account closure a confirmation mail will be sent.
### Response
There are two types of responses.
| Status code | Description |
| -------- | ------- |
| 200 | Sends password reset link via email |
| 400 | A detailed error respose |

#### Response Examples
##### 200 Ok
```
{
  Account closure email sent successfully. Message ID: <267820650611.89563063591@smtp-relay.mailin.fr>}
}
```
##### 400 Bad request
```
{
    "error": "Detailed error response."
}
```

---




