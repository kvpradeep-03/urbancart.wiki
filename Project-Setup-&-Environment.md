## UrbanCart is a full-stack e-commerce platform built with Django REST Framework and React.
This guide walks you through setting up the project locally for development.

## 📌 Prerequisites
Ensure the following tools are installed

## Required
 - Python 3.10+
 - Node.js 18+
 - MySQL 8+
 - Git

## Recommended
 - virtualenv / venv
 - MySQL Workbench or phpMyadmin
 - Postman (API testing)
 - Docker (optional for container setup)

## Verify installations:
 - python --version
 - node -v
 - mysql --version
 - git --version

---

## 1. Clone the Repository
```
git clone https://github.com/yourusername/urbancart.git
cd urbancart
```

---

## 2. Backend Setup (Django)
Create virtual environment
```
python -m venv venv
```

#### Activate the created env

##### Windows
```
venv\Scripts\activate
```
##### Mac/Linux
```
source venv/bin/activate
```
#### Install dependencies
```
pip install -r requirements.txt
```
#### If requirements file is missing:
```
pip install django djangorestframework mysqlclient python-dotenv cloudinary django-cors-headers whitenoise djangorestframework-simplejwt
```

---

## 3. Environment Variables Setup

Create a ```.env``` file in the backend root directory
This file stores sensitive configuration and credentials required for the application to run.
#### TIDB Account setup
 - TiDB is an open-source, MySQL compatible, distributed SQL database.
 - Create a TiDB Cloud account and create a cluster.
 - After cluster creation, obtain:
    - host
    - port
    - username
    - password
    - CA SSL certificate
 - Store SSL Certificate by Creating a directory in the project root:
    ```
    mkdir certs
    ```
 - Place the downloaded CA certificate inside.
    ##### Example: #####
    ```
    certs/isrgrootx1.pem
    ```
  Reference this path in your `.env` file.
#### Cloudinary Account setup ####
 - Cloudinary is a software-as-a-service (SaaS) solution providing end-to-end cloud-based media management services for websites and applications
    ##### Steps: #####
    - Create a Cloudinary account.
    - From the dashboard, copy:
        - ``` CLOUDINARY_CLOUD_NAME ```
        - ``` CLOUDINARY_API_KEY ```
        - ``` CLOUDINARY_API_SECRET ```
    - Add them to your .env file.This enables optimized image delivery and reduces server load.
#### Razorpay Account Setup (Payment Gateway) ####
 - Razorpay is used to securely process payments.
    ##### Steps: #####
     - Create an account at:
        ```
        https://razorpay.com/
        ```
     - Navigate to:
        ```
        Dashboard → Settings → API Keys
        ```
     - Generate keys and copy:
         - ``` Key ID ```
         - ``` Key Secret ```
     - Use Test Mode during development.

     - Add to ```.env```:
        ```
        RAZORPAY_KEY_ID=rzp_test_xxxxxxxxx
        RAZORPAY_KEY_SECRET=xxxxxxxxxxxx
        ```
    ##### Notes
     - Switch to Live keys only in production(Optional if you need realtime transaction).
     - Never expose Razorpay secret keys on the frontend.

#### Brevo (Sendinblue) Email Service Setup
 - Brevo is used for transactional emails such as order confirmations.
    ##### Steps #####
    - Create an account:  
        ```       
        https://www.brevo.com/
        ````
    - Verify your sender email.

    - Navigate to:
        ```
        SMTP & API → SMTP Settings
        ```
    ##### Copy:
     - ```SMTP server```
     - ```login```
     - ```password```

  - Add to ```.env```:
    ```
    BREVO_SMTP_SERVER=smtp-relay.brevo.com
    BREVO_SMTP_LOGIN=your_login
    BREVO_SMTP_PASSWORD=your_password
    DEFAULT_FROM_EMAIL=noreply@yourdomain.com
    ```
    ##### Notes
    - Verify sender email before sending emails.
    - Use transactional templates for production.

```
SECRET_KEY=your-secret-key

DEBUG=True

ALLOWED_HOSTS=127.0.0.1,localhost

# Database
DB_NAME=<Your_TIDB_cluster_username>
DB_USER=<Your_TIDB_cluster_root>
DB_PASSWORD=<Your_TIDB_cluster_password>
DB_HOST=<Your_TIDB_cluster_host>
DB_PORT=4000
CA_PATH=<Your_TIDB_SSL_path>

# Cloudinary
CLOUDINARY_CLOUD_NAME= xxxxxxxxxx
CLOUDINARY_API_KEY= xxxxxxxxxx
CLOUDINARY_API_SECRET= xxxxxxxxx

# Razorpay
RAZORPAY_KEY_ID= xxxxxxxxxx
RAZORPAY_KEY_SECRET= xxxxxxxxxx

# Brevo Email
BREVO_SMTP_SERVER=smtp-relay.brevo.com
BREVO_SMTP_LOGIN=your_login
BREVO_SMTP_PASSWORD=your_password
DEFAULT_FROM_EMAIL=noreply@yourdomain.com
```
#### Notes
 - ```DEBUG=True``` for local development only
 - Never commit ```.env``` to version control
 - Use strong ```SECRET_KEY``` in production

---

## 4. Database Setup ##
 In ` settings.py ` use this database setup exactly according to our `.env` context
```
DATABASES = {
    "default": {
        "ENGINE": "django.db.backends.mysql",
        "NAME": os.getenv("DB_NAME"),
        "USER": os.getenv("DB_USER"),
        "PASSWORD": os.getenv("DB_PASSWORD"),
        "HOST": os.getenv("DB_HOST"),
        "PORT": os.getenv("DB_PORT"),
        "OPTIONS": {
            "ssl_mode": "VERIFY_IDENTITY",
            "ssl": {"ca": os.getenv("CA_PATH")},
        },
    }
}
```

After database creation, run:
```
python manage.py migrate
```

---


## 5. Create Admin User
 Admin user who has a privilege to perform all operations at admin pannel.
```
python manage.py createsuperuser
```

Follow prompts to set credentials.

---


## 6. Run Backend Server
To run the server locally
```
python manage.py runserver
```

Backend runs at:
```
http://127.0.0.1:8000/
```

Admin panel:
```
http://127.0.0.1:8000/admin/
```

#### Note ####
 - The production base url  will be like this
    ```
    https://urbancart-w92a.onrender.com
    ```

---


## 7. Frontend Setup

Navigate to frontend directory:
```
cd frontend
```

Install dependencies:
```

npm install
```

Start development server:
```

npm run dev
```
Frontend runs at:
```
http://localhost:5173
```

---

## 8. Connecting Frontend & Backend

Ensure frontend API base URL points to:
```
http://127.0.0.1:8000/api/
```

If using environment config:
```

VITE_API_BASE_URL=http://127.0.0.1:8000/api/
```

---

## 9. Verify Installation

✔ Backend running <br>
✔ Frontend running <br>
✔ Admin panel accessible <br>
✔ User registration works <br>
✔ Products load successfully 

If all pass → system is ready.

---

To know about `Dockerization`, `CI/CD workflows` and `Production Environments` move to next pages.