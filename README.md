# Django E-Commerce Platform

A robust, fully-featured e-commerce platform built with Django. This application provides a complete shopping flow from product discovery and cart management to address validation, secure credit card checkout using Stripe, order status tracking, coupons, and a refund request system.

---

## 🚀 Key Features

* **User Authentication**: Integrated using `django-allauth`, supporting secure registration, login, email verification, and password management.
* **Product Catalog**: Home page displaying items with pagination, categories (e.g., Shirt, Sport wear, Outwear), discount prices, and badges (Primary, Secondary, Danger labels).
* **Shopping Cart**: Real-time management of cart items. Users can add products, increase or decrease quantities, or remove items directly from the checkout summary.
* **Coupons & Promo Codes**: Ability to apply promotional code coupons to get flat-rate discounts on orders.
* **Secure Stripe Payments**: Full checkout flow using Stripe. Supports:
  * Single-use card payments.
  * Saving cards to user profiles for one-click payments.
  * Robust Stripe API error handling.
* **Address Book**: Separate shipping and billing address forms with a country selection dropdown (powered by `django-countries`), options to set default addresses, and automatic reuse of defaults.
* **Refund System**: Users can request refunds for their purchases using unique order reference codes.
* **Developer Experience**: Includes `django-debug-toolbar` for SQL query profiling, view inspection, and template debugging.

---

## 🛠 Tech Stack

* **Backend**: Django (Python)
* **Frontend**: HTML5, Vanilla CSS, Bootstrap 4, Django Templates
* **Database**: SQLite (Development) / Easily configurable to PostgreSQL/MySQL
* **Payments**: Stripe API
* **Key Python Dependencies**:
  * `django-allauth` (Authentication backend)
  * `django-countries` (Country fields)
  * `django-crispy-forms` (Bootstrap-styled form rendering)
  * `stripe` (Official Python wrapper for Stripe APIs)
  * `python-decouple` (Environment configuration management)

---

## 📂 Project Structure

```text
django-ecommerce-master/
│
├── core/                       # Core application logic
│   ├── migrations/             # Database migration files
│   ├── templatetags/           # Custom template tags for cart count, etc.
│   ├── admin.py                # Admin site model registrations & customizations
│   ├── forms.py                # Checkout, Coupon, Refund, and Payment forms
│   ├── models.py               # Database schemas (Item, Order, Address, Payment, Coupon, Refund)
│   ├── urls.py                 # Views URL routing configuration
│   └── views.py                # Class-based & function-based view controllers
│
├── djecommerce/                # Project configuration folder
│   ├── settings/               # Environment-split settings
│   │   ├── __init__.py
│   │   ├── base.py             # General Django settings
│   │   ├── development.py      # Local development (SQLite, debug toolbar)
│   │   └── production.py       # Production-ready configuration
│   ├── urls.py                 # Main URL routing (admin, allauth accounts, core app)
│   └── wsgi.py                 # Web Server Gateway Interface configuration
│
├── static_in_env/              # Static files (CSS, JS, Images, Bootstrap assets)
├── templates/                  # Base HTML layout and page templates
├── db.sqlite3                  # Development database
├── manage.py                   # Django CLI utility
├── requirements.txt            # Python package dependencies list
└── .env                        # Local environment configuration secrets
```

---

## ⚙️ Schema Diagram

Here is a summary of the relationships between the primary models in `core/models.py`:

```mermaid
classDiagram
    class UserProfile {
        +User user
        +String stripe_customer_id
        +Boolean one_click_purchasing
    }
    class Item {
        +String title
        +Float price
        +Float discount_price
        +String category
        +String label
        +String slug
        +String description
        +Image image
    }
    class OrderItem {
        +User user
        +Boolean ordered
        +Item item
        +Integer quantity
    }
    class Order {
        +User user
        +String ref_code
        +List~OrderItem~ items
        +DateTime start_date
        +DateTime ordered_date
        +Boolean ordered
        +Address shipping_address
        +Address billing_address
        +Payment payment
        +Coupon coupon
        +Boolean being_delivered
        +Boolean received
        +Boolean refund_requested
        +Boolean refund_granted
    }
    class Address {
        +User user
        +String street_address
        +String apartment_address
        +Country country
        +String zip
        +String address_type
        +Boolean default
    }
    class Payment {
        +String stripe_charge_id
        +User user
        +Float amount
        +DateTime timestamp
    }
    class Coupon {
        +String code
        +Float amount
    }
    class Refund {
        +Order order
        +String reason
        +Boolean accepted
        +String email
    }

    UserProfile --> Order : "Profiles users"
    OrderItem --> Item : "References product"
    Order *-- OrderItem : "Contains multiple"
    Order --> Address : "Shipping & Billing"
    Order --> Payment : "Processed by"
    Order --> Coupon : "Discount applied"
    Refund --> Order : "Refers to"
```

---

## ⚙️ Installation & Setup

Follow these steps to run the application locally:

### 1. Prerequisites
Ensure you have **Python 3.x** and **pip** installed.

### 2. Clone the Repository
```bash
git clone <repository_url>
cd django-ecommerce-master
```

### 3. Create & Activate a Virtual Environment
```bash
# Windows
python -m venv env
env\Scripts\activate

# macOS / Linux
python3 -m venv env
source env/bin/activate
```

### 4. Install Dependencies
```bash
pip install -r requirements.txt
```

### 5. Environment Variables Setup
Create a `.env` file in the root directory (or update the existing one) with your credentials:
```env
SECRET_KEY=your-django-secret-key
DEBUG=True
STRIPE_TEST_PUBLIC_KEY=pk_test_...
STRIPE_TEST_SECRET_KEY=sk_test_...
```

### 6. Run Database Migrations
Create the SQLite database tables:
```bash
python manage.py migrate
```

### 7. Create a Superuser
To access the Django Admin Dashboard (`/admin`), create an administrative account:
```bash
python manage.py createsuperuser
```

### 8. Start the Development Server
```bash
python manage.py runserver
```
Visit the website in your browser at `http://127.0.0.1:8000/`.

---

## 🛡️ License
This project is licensed under the MIT License. Feel free to use and adapt it as needed.
