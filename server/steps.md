# React - Django Project Setup

### 1. Install Virtual Environment

```bash
pip install virtualenv
```

### 2. Create Virtual Environment

```bash
virtualenv env_name
```

### 3. Activate Virtual Environment

```bash
env_name\scripts\activate
```

### 4. Install Django

```bash
pip install django
```

### 5. Create Django Project

```bash
django-admin startproject project_name .
```

### 6. Run Django Server

```bash
py manage.py runserver
```

---

# Django Application Setup

### 7. Create `views.py` and `models.py`

Create these files inside your application folder.

#### `views.py`

```python
from django.http import JsonResponse
from django.views.decorators.csrf import csrf_exempt
import json
from server.models import *
```

#### `models.py`

```python
from django.db import models
```

### 8. Configure `urls.py`

Remove the unwanted/default lines from `urls.py` and add the required URL patterns for your application.

Example:

```python
from django.urls import path
from . import views

urlpatterns = [
    path("district/", views.district),
]
```

### 9. Add Application to `INSTALLED_APPS`

Open:

```text
settings.py
```

Add your application name to `INSTALLED_APPS`.

Example:

```python
INSTALLED_APPS = [
    # ...
    "server",
]
```

---

# Database / Models Setup

### 10. Create and Apply Migrations

After creating your models, run the following commands in order.

#### Create migrations

```bash
py manage.py makemigrations
```

If you want to specify a particular app:

```bash
py manage.py makemigrations project_name
```

#### Apply migrations

```bash
py manage.py migrate
```

---

# Connect Django with Frontend

### 11. Install CORS Package

```bash
pip install django-cors-headers
```

Open `settings.py` and make the following changes.

#### 1. Add `corsheaders` to `INSTALLED_APPS`

```python
INSTALLED_APPS = [
    # ...
    "corsheaders",
]
```

#### 2. Add `CorsMiddleware` to `MIDDLEWARE`

```python
MIDDLEWARE = [
    "corsheaders.middleware.CorsMiddleware",
    # ...
]
```

#### 3. Allow frontend requests

For development, you can allow all origins:

```python
CORS_ALLOW_ALL_ORIGINS = True
```

Or, preferably, allow only your React development server:

```python
CORS_ALLOWED_ORIGINS = [
    "http://localhost:5173",
]
```

After changing `settings.py`, restart the Django server:

```bash
py manage.py runserver
```



# JWT Authentication Setup (Access Token Only)

### 1. Install Required Packages

Run these commands inside your activated virtual environment:

```bash
pip install djangorestframework
pip install djangorestframework-simplejwt
```

### 2. Configure `settings.py`

Add `rest_framework` to `INSTALLED_APPS`:

```python
INSTALLED_APPS = [
    # Existing applications
    'rest_framework',
]
```

Add the JWT access token lifetime configuration:

```python
from datetime import timedelta

SIMPLE_JWT = {
    'ACCESS_TOKEN_LIFETIME': timedelta(minutes=30),
}
```

Here, the access token expires after 30 minutes.

### 3. Import JWT Classes in `views.py`

Add these imports:

```python
from rest_framework_simplejwt.tokens import AccessToken
from rest_framework_simplejwt.exceptions import TokenError
```

### 4. Generate an Access Token During Login

After checking the user's email, password, and approval status, generate the access token:

```python
access = AccessToken()
access['user_id'] = user.id

return JsonResponse({
    "msg": "Login Successful",
    "user_id": user.id,
    "access": str(access)
})
```

Only the access token is returned. No refresh token is generated or sent to React.

### 5. Validate the Access Token in Protected Django Views

React sends the token through the `Authorization` header:

```javascript
headers: {
    Authorization: `Bearer ${access}`
}
```

Django receives and validates it:

```python
auth_header = request.headers.get('Authorization', '')
parts = auth_header.split()

if len(parts) != 2 or parts[0].lower() != 'bearer':
    return JsonResponse({"msg": "Token missing or invalid"}, status=401)

try:
    access_token = AccessToken(parts[1])
    user_id = access_token['user_id']

except (TokenError, KeyError):
    return JsonResponse({
        "msg": "Invalid or expired access token"
    }, status=401)
```

After successful validation, use `user_id` to retrieve the logged-in user's data.

### Important

- Only the access token is used.
- The access token expires after 30 minutes.
- Once it expires, the user must log in again.
- Every protected API must validate the access token before returning user-specific data.
