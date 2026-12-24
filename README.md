# Django Ecommerce Store

A full-stack e-commerce web application built with **Django 4.2**, **Bootstrap 5**, and **SQLite**. It supports product browsing, category filtering, search, session- and database-backed shopping carts, user authentication and profiles, guest/logged-in checkout, and superuser order management dashboards.

## Features

### Storefront (`store`)
- Responsive homepage displaying products with **Sale** badges and sale pricing support
- Individual product detail pages with images, descriptions, pricing, and quantity selection
- Category summary page and category-filtered product views
- Product search across names and descriptions

### User Accounts & Profiles (`store`)
- User registration, login, and logout using Django's built-in authentication
- Automatic `Profile` and `ShippingAddress` creation via `post_save` signals on signup
- Account management pages to update user info, shipping details, and password

### Shopping Cart (`cart`)
- Session-backed cart available site-wide via a custom context processor
- AJAX-powered add, update quantity, and remove actions (jQuery + `JsonResponse`)
- Automatic cart persistence in `Profile.old_cart` for authenticated users and restoration on login
- Dynamic cart subtotal calculation with sale price support

### Checkout & Orders (`payment`)
- Support for both **logged-in users** (pre-filled shipping details) and **guest checkout**
- Multi-step flow: Shipping Info → Billing Info → Order Placement
- Order and `OrderItem` creation in the database, with automatic cart clearing after placement
- Superuser-only dashboards for **Shipped** and **Unshipped** orders, plus individual order detail views
- Automatic `date_shipped` timestamping via a `pre_save` signal when an order is marked as shipped

### Admin Panel
- Django Admin configured with inline `Profile` editing on `User`
- Inline `OrderItem` editing inside `Order` with read-only `date_ordered`

## Tech Stack

- **Backend:** Python, Django 4.2.4
- **Database:** SQLite3 (default development database)
- **Frontend:** HTML5, CSS3, Bootstrap 5.2.3, Bootstrap Icons, jQuery 3.7.1
- **Media Handling:** Django `ImageField` (requires `Pillow`)

## Project Structure

```text
.
├── ecom/          # Project configuration (settings, root URLs, WSGI/ASGI)
├── store/         # Products, categories, profiles, auth, search, and storefront views
├── cart/          # Session/DB shopping cart logic, context processor, and AJAX views
├── payment/       # Shipping addresses, checkout flow, orders, and shipping dashboards
├── static/        # Static assets (CSS, JS, favicon)
├── media/         # Uploaded product images
├── manage.py
└── db.sqlite3     # Local SQLite database (optional for repo)
```

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/RayaanAlmas-8/Django-online-shop.git
cd Django-online-shop
```

### 2. Create and activate a virtual environment

```bash
# Windows (PowerShell)
python -m venv venv
.\venv\Scripts\Activate.ps1

# macOS / Linux
python3 -m venv venv
source venv/bin/activate
```

### 3. Install dependencies

```bash
pip install django==4.2.4 pillow
```

### 4. Apply migrations and create a superuser

```bash
python manage.py migrate
python manage.py createsuperuser
```

### 5. Run the development server

```bash
python manage.py runserver
```

Visit `http://127.0.0.1:8000/` for the storefront and `http://127.0.0.1:8000/admin/` for the Django admin panel.

## Main Routes

| Path | App | Description |
| --- | --- | --- |
| `/` | `store` | Storefront homepage |
| `/search/` | `store` | Search products by name or description |
| `/about/` | `store` | About page |
| `/product/<id>` | `store` | Product detail page |
| `/category_summary/` | `store` | All product categories |
| `/category/<name>` | `store` | Products filtered by category |
| `/register/`, `/login/`, `/logout/` | `store` | Authentication routes |
| `/update_user/`, `/update_info/`, `/update_password/` | `store` | User profile, shipping, and password settings |
| `/cart/` | `cart` | Shopping cart summary |
| `/cart/add/`, `/cart/update/`, `/cart/delete/` | `cart` | AJAX cart endpoints |
| `/payment/checkout` | `payment` | Shipping information checkout step |
| `/payment/billing_info` | `payment` | Billing form and order review step |
| `/payment/process_order` | `payment` | Order submission endpoint |
| `/payment/shipped_dash` | `payment` | Superuser dashboard for shipped orders |
| `/payment/not_shipped_dash` | `payment` | Superuser dashboard for unshipped orders |
| `/payment/orders/<id>` | `payment` | Superuser order detail page |
| `/admin/` | Django Admin | Administration interface |

## Notes & Production Checklist

- **Payment Processing:** The billing form in `payment/forms.py` collects billing details for checkout demonstration and creates orders directly without calling an external payment gateway (e.g., Stripe or PayPal). Integrate a real payment provider before using this in production.
- **Security Settings:** Before deploying or pushing to a public repository, move `SECRET_KEY` to an environment variable, set `DEBUG = False`, configure `ALLOWED_HOSTS`, and avoid committing sensitive local data or `db.sqlite3`.
- **Category Links:** The navbar currently includes example category links (`Programming Books` and `Marketing Books`). Update them in `store/templates/navbar.html` or create matching categories in the Django Admin panel.

## Acknowledgements

This project builds on the [Codemy.com](https://codemy.com/) Django Ecommerce course and uses a Bootstrap storefront template.
