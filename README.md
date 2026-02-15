# 📦 E-Commerce Backend — To‘liq Arxitektura (Django + DRF)

## 🧱 TEXNOLOGIYALAR

* **Python** 3.x
* **Django**
* **Django Rest Framework**
* **PostgreSQL** (Production) / **SQLite** (Development)
* **JWT Authentication**
* **Stripe** (payment)
* **Gmail App Password** (email verify / reset)
* **Pagination** — `LimitOffsetPagination`

---

## 📁 PROJECT STRUCTURE

```
ecommerce/
├── ecommerce/
│   ├── settings.py
│   ├── urls.py
│   ├── asgi.py
│   └── wsgi.py
│
├── apps/
│   ├── accounts/
│   │   ├── models.py        # Custom User
│   │   ├── serializers.py   # Register, Login, Profile
│   │   ├── views.py
│   │   ├── urls.py
│   │   └── permissions.py
│   │
│   ├── products/
│   │   ├── models.py        # Category, Product
│   │   ├── serializers.py
│   │   ├── views.py
│   │   └── urls.py
│   │
│   ├── orders/
│   │   ├── models.py        # Order, OrderItem, Cart
│   │   ├── serializers.py
│   │   ├── views.py
│   │   └── urls.py
│   │
│   ├── payments/
│   │   ├── stripe.py        # Stripe logic
│   │   └── views.py
│
├── manage.py
└── requirements.txt
```

---

## 👥 USER ROLELAR

### 1️⃣ User (Xaridor)

* Ro‘yxatdan o‘tadi
* Email tasdiqlaydi
* Mahsulotlarni ko‘radi
* Savatchaga qo‘shadi
* Buyurtma qiladi
* Stripe orqali to‘lov qiladi
* Buyurtmalar tarixini ko‘radi
* Profilini tahrirlaydi

---

### 2️⃣ Admin (Staff User)

* `/admin` panel orqali kiradi
* Category CRUD
* Product CRUD
* Buyurtmalarni ko‘rish / status o‘zgartirish
* Cheklangan permissionlar

---

### 3️⃣ SuperAdmin

* `python manage.py createsuperuser`
* **Full access**
* Admin yaratadi
* Permissionlarni boshqaradi
* Hamma model va userlar ustidan nazorat

---

## 🔐 AUTHENTICATION FLOW

```
REGISTER → EMAIL VERIFY → LOGIN → JWT TOKEN
FORGOT PASSWORD → EMAIL VERIFY → NEW PASSWORD → LOGIN
```

---

## 🌐 API URL LAR VA VAZIFALARI

### 🏠 1. `/` — Home Page

**Access:** Public
**Method:** `GET`

**Vazifasi:**

* Barcha mahsulotlarni chiqaradi
* Pagination: `limit=48&offset=0`

---

### 📝 2. `/register`

**Access:** Public
**Method:** `POST`

**Fields:**

```json
{
  "first_name": "",
  "last_name": "",
  "email": "",
  "username": "",
  "phone_number": "",   // OPTIONAL
  "password": "",
  "confirm_password": ""
}
```

**Vazifasi:**

* User yaratadi (`is_active=False`)
* Emailga **6 xonali tasdiqlash kodi** yuboradi

---

### ✉️ 3. `/verify-email`

**Access:** Public
**Method:** `POST`

**Fields:**

```json
{
  "email": "",
  "code": "123456"
}
```

**Vazifasi:**

* Kod to‘g‘ri bo‘lsa:

  * User `is_active=True`
  * Redirect → `/login`

---

### 🔑 4. `/login`

**Access:** Public
**Method:** `POST`

**Fields:**

```json
{
  "username": "",
  "password": ""
}
```

**Vazifasi:**

* JWT `access` va `refresh` token qaytaradi

---

### 🔁 5. `/forget-password`

#### 1-qadam

**Method:** `POST`

```json
{
  "email": ""
}
```

→ Emailga tasdiqlash kodi yuboriladi

#### 2-qadam — `/verify-email`

```json
{
  "email": "",
  "code": "",
  "new_password": "",
  "confirm_password": ""
}
```

→ Redirect `/login`

---

### 👤 6. `/profile`

**Access:** User (JWT)

**Methodlar:**

* `GET` — profilni ko‘rish
* `PUT / PATCH` — profilni yangilash

**Fields:**

* first_name
* last_name
* email
* username
* phone_number (optional)

---

### 📜 7. `/order-history`

**Access:** User (JWT)
**Method:** `GET`

**Vazifasi:**

* User sotib olgan barcha buyurtmalar
* Pagination bilan

---

### 🛒 8. `/active-cart`

**Access:** User (JWT)

**Methodlar:**

* `GET` — savatchani ko‘rish
* `POST` — mahsulot qo‘shish
* `PATCH` — quantity o‘zgartirish
* `DELETE` — o‘chirish

---

### 🗂 9. `/category/<slug>/`

**Access:** Public
**Method:** `GET`

**Vazifasi:**

* Berilgan category ichidagi mahsulotlar
* Pagination: `limit=48&offset=0`

---

## 🧩 MODELLAR (ASOSIY)

### User (Custom)

```python
first_name
last_name
email
username
phone_number  # optional
is_active
is_staff
```

---

### Category

```python
name
slug
```

---

### Product

```python
name
price
description
categories = ManyToMany(Category)
stock
image
```

---

### Order

```python
user
status  # pending, paid, delivered
total_price
created_at
```

---

### Cart

```python
user
product
quantity
```

---

## 💳 STRIPE INTEGRATION

### `settings.py`

```python
STRIPE_PUBLIC_KEY = "pk_test_********"
STRIPE_SECRET_KEY = "sk_test_********"
```

### Flow:

1. `/create-checkout-session`
2. Stripe checkout page
3. Webhook → Order status = `paid`

---

## 📧 EMAIL (GMAIL APP PASSWORD)

### `settings.py`

```python
EMAIL_BACKEND = "django.core.mail.backends.smtp.EmailBackend"
EMAIL_HOST = "smtp.gmail.com"
EMAIL_PORT = 587
EMAIL_USE_TLS = True
EMAIL_HOST_USER = "your@gmail.com"
EMAIL_HOST_PASSWORD = "APP_PASSWORD"
```

**Ishlatiladi:**

* Register email verify
* Forget password

---

## 🔐 PERMISSIONS (YAKUNIY JADVAL)

| URL                | Access             |
| ------------------ | ------------------ |
| `/`                | Public             |
| `/register`        | Public             |
| `/verify-email`    | Public             |
| `/login`           | Public             |
| `/profile`         | User               |
| `/active-cart`     | User               |
| `/order-history`   | User               |
| `/category/<slug>` | Public             |
| `/admin/*`         | Admin & SuperAdmin |

---

## ✅ XULOSA

* Arxitektura **scalable**
* Frontend (React / Next / Mobile) bilan mos
* `/admin` — backoffice
* API — client uchun
* Phone number **optional** va kengaytirishga tayyor
  
---
