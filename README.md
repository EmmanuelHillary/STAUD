# STAUD — Student Accommodation Platform

STAUD is a web platform that helps Nigerian university students find off-campus accommodation (hostels and apartments) near their campus, and gives estate agents, property developers and property owners a dashboard to list and manage their properties.

It is built with **Django 3.2** and **Django REST Framework**. A versioned JSON API drives server-rendered HTML pages that load their data with JavaScript.

---

## Table of Contents

- [Features](#features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Configuration](#configuration)
- [API Reference](#api-reference)
- [Frontend Routes](#frontend-routes)
- [Data Model](#data-model)
- [Admin](#admin)
- [Troubleshooting](#troubleshooting)
- [Roadmap](#roadmap)
- [Author](#author)

---

## Features

### For students
- **Search and filter** accommodation by campus, type (hostel or apartment), price range, room size, furnishing and address
- **Browse** all listings, hostels only, apartments only, **most searched** and **most sold** properties
- **Detailed listing pages** with image galleries, top features, agent contact details and view tracking
- **Request accommodation**: submit an order with budget, campus, preferred location and room size, and get a confirmation email
- **Agency directory**: browse property companies, their featured agents and their listings
- **Newsletter**: subscribe with double opt-in email confirmation, and unsubscribe with one click
- **Contact form** with email notification

### For agents
- Account registration with **email verification**
- Login with username **or** email
- **Agent dashboard**: overview and most-clicked listings
- **Post, edit and delete listings** ("STAUDs"), with multiple image uploads and feature tags
- Profile page with rating, sales count and verification status

### Content
- **Blog** app with categories (Campus News, STAUD Gists, Real Estate Info, STAUD Advice), Markdown content, threaded comments (MPTT), likes, hit counting and a trending algorithm

---

## Tech Stack

| Layer | Technology |
|---|---|
| Language | Python 3.8 to 3.10 |
| Framework | Django 3.2 |
| API | Django REST Framework (session authentication) |
| Database | SQLite (development), MySQL supported via `mysqlclient` |
| Frontend | Django templates, Bootstrap, vanilla JS / jQuery (`fetch`, `$.ajax`) |
| Email | SMTP (Gmail), with SendGrid scaffolding |
| Extras | `django-mptt`, `django-hitcount`, `django-markdown-deux`, `django-crispy-forms`, `python-dotenv` |

---

## Project Structure

```
STAUD/
├── STAUD/              # Project settings, root URLconf, WSGI/ASGI
├── accommodation/      # Listings, campuses, images, features, create/edit logic
├── accounts/           # Agents, bloggers, login/registration, email confirmation
├── blog/               # Posts, comments, likes, trending
├── company/            # Property agencies and their social handles
├── contact/            # Contact form + notification email
├── frontend/           # Views that render the HTML pages
├── index/              # Homepage API (featured listings and filter options)
├── order/              # Accommodation requests from students
├── subscribe/          # Newsletter subscribers and newsletters
├── templates/          # HTML templates (one folder per page)
├── static/             # Page-specific CSS, JS and images
├── media/              # User uploads (listing and profile images)
├── manage.py
└── requirements.txt
```

---

## Getting Started

### Prerequisites
- Python 3.8 to 3.10
- `pip` and `venv`
- (Optional) MySQL server and client headers if you plan to use MySQL

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/EmmanuelHillary/STAUD.git
cd STAUD

# 2. Create and activate a virtual environment
python -m venv env
source env/bin/activate        # Windows: env\Scripts\activate

# 3. Install dependencies
pip install -r requirements.txt
pip install djangorestframework django-mptt django-hitcount django-markdown-deux

# 4. Apply migrations
python manage.py migrate

# 5. Create an admin user
python manage.py createsuperuser

# 6. Run the development server
python manage.py runserver
```

Then open:
- **Site:** http://127.0.0.1:8000/
- **Admin:** http://127.0.0.1:8000/admin/
- **API root:** http://127.0.0.1:8000/staud/api/v1/

> **Note:** `requirements.txt` doesn't yet list `djangorestframework`, `django-mptt`, `django-hitcount` or `django-markdown-deux`, so step 3 installs them separately.

### Seed data
Listings depend on campuses. After logging into the admin, create at least one **Campus**, then add **Companies**, **Agents** and **Accommodations**.

---

## Configuration

Settings live in `STAUD/settings.py`. `python-dotenv` is loaded at startup, so values can be read from a `.env` file in the project root.

Recommended `.env`:

```env
SECRET_KEY=change-me
DEBUG=True
ALLOWED_HOSTS=127.0.0.1,localhost

EMAIL_HOST_USER=you@example.com
EMAIL_HOST_PASSWORD=your-app-password
ADMIN_HOST_USER=admin@example.com

SENDGRID_API_KEY=optional
```

| Setting | Purpose |
|---|---|
| `SECRET_KEY` | Django cryptographic signing key |
| `DEBUG` / `ALLOWED_HOSTS` | Set `DEBUG=False` and list your domain(s) in production |
| `EMAIL_HOST_USER` / `EMAIL_HOST_PASSWORD` | SMTP account used to send confirmation, order and contact emails (for Gmail, use an app password) |
| `ADMIN_HOST_USER` | Inbox that receives internal notifications |
| `TIME_ZONE` | Defaults to `Africa/Lagos` |
| `MEDIA_ROOT` / `STATIC_ROOT` | `media/` for uploads, `static_cdn/` for `collectstatic` output |

> **Security:** Never commit real credentials. Keep `.env` and `db.sqlite3` out of version control, and read secrets with `os.environ.get(...)` in `settings.py`.

### Using MySQL
Replace the `DATABASES` block in `settings.py`:

```python
DATABASES = {
    "default": {
        "ENGINE": "django.db.backends.mysql",
        "NAME": os.environ.get("DB_NAME"),
        "USER": os.environ.get("DB_USER"),
        "PASSWORD": os.environ.get("DB_PASSWORD"),
        "HOST": os.environ.get("DB_HOST", "localhost"),
        "PORT": os.environ.get("DB_PORT", "3306"),
    }
}
```

---

## API Reference

Base URL: `/staud/api/v1/`

Authentication uses **Django sessions** (log in through `accounts/login/`). By default, reads are public and writes require authentication (`IsAuthenticatedOrReadOnly`). Request bodies are `multipart/form-data` or `application/x-www-form-urlencoded`.

### Home
| Method | Endpoint | Description |
|---|---|---|
| GET | `/` | Featured listings plus filter options (campuses, types, price ranges) |

### Accommodations
| Method | Endpoint | Description |
|---|---|---|
| GET | `/accommodations/` | Filtered search (see query params below) |
| GET | `/accommodations/<id>/` | Listing detail (increments view count) |
| GET | `/accommodations/hostels/` | All hostels |
| GET | `/accommodations/apartments/` | All apartments |
| GET | `/accommodations/most-searched/` | Top 10 by views |
| GET | `/accommodations/most-sold/` | Top 10 by units sold |
| GET / POST | `/accommodations/create/<username>/` | Get form options / create a listing 🔒 |
| GET / POST | `/accommodations/edit/<username>/<id>/` | Get / update a listing 🔒 |
| POST | `/accommodations/delete/<username>/<id>/` | Delete a listing 🔒 |

**Search query parameters** (`/accommodations/`):

| Param | Example values |
|---|---|
| `type` | `All Types`, `Apartment`, `Hostel` |
| `campus` | `All Schools` or a campus name |
| `price` | `No Range`, `N100,000 and below`, `Between N200,000 and N100,000`, `N500,000 and above` |
| `room_size` | `Any Size`, `One man room`, `Self contain`, `Miniflat`, … |
| `furnished` | `All Options`, `Yes`, `No` |
| `address` | Free-text, case-insensitive match |

```bash
curl "http://127.0.0.1:8000/staud/api/v1/accommodations/?type=Hostel&campus=All%20Schools&price=No%20Range&room_size=Any%20Size&furnished=All%20Options"
```

### Accounts
| Method | Endpoint | Description |
|---|---|---|
| POST | `/accounts/login/` | Log in with `username` (or email) and `password` |
| GET | `/accounts/register/` | Registration form options (account types, agencies) |
| GET | `/accounts/email/confirm/?email=&conf_num=` | Confirm an agent's email |
| GET | `/accounts/<username>/` | Agent dashboard data 🔒 (owner only) |
| GET | `/accounts/<username>/listings/` | Agent's listings 🔒 (owner only) |

### Companies, Orders, Contact, Newsletter
| Method | Endpoint | Description |
|---|---|---|
| GET | `/company/` | List agencies |
| GET | `/company/<id>/` | Agency detail with featured agents and listings |
| GET / POST | `/order/` | List / submit an accommodation request |
| POST | `/contact/` | Send a contact message |
| POST | `/subscribe/` | Subscribe (sends a confirmation email) |
| GET | `/subscribe/confirm/?email=&conf_num=` | Confirm a subscription |
| GET | `/subscribe/unsubscribe/?email=&conf_num=` | Unsubscribe |

🔒 = requires an authenticated session belonging to the agent named in the URL.

---

## Frontend Routes

| Path | Page |
|---|---|
| `/` | Homepage with search and featured listings |
| `/accommodations/`, `/hostels/`, `/apartments/` | Listing pages |
| `/most-searched/`, `/most-sold/` | Popular listings |
| `/accommodation/<id>/` | Listing detail |
| `/companies/`, `/company/<id>/` | Agency directory and detail |
| `/order/` | Request accommodation |
| `/sign-in/`, `/register/` | Agent authentication |
| `/agent/dashboard/<username>/` | Agent dashboard |
| `/agent/dashboard/<username>/listings/` | Manage listings |
| `/agent/dashboard/<username>/post-staud/` | Create a listing |
| `/agent/dashboard/<username>/edit-staud/<id>/` | Edit a listing |
| `/agent/dashboard/<username>/profile/` | Agent profile |
| `/about-FAQ/`, `/contact-us/`, `/privacy-terms/` | Info pages |

---

## Data Model

```
Campus ──< Location
Campus ──< Accommodation >── AccommodationInfo >── Company
                 │                                   │
                 ├──< AccommodationImage             ├──< Agent
                 ├──< TopFeature                     └──< CMSocialMedia
                 └──> Agent

Order            (student accommodation request, Pending/Completed)
Subscribe ──< Newsletter (M2M)
Contact
Blogger ──< Post ──< Comments (MPTT tree)
                 └──< PostLikes
```

**Key `Accommodation` fields:** type (Hostel or Apartment), campus, address, sex (Male, Female or Unisex), price (₦), room size, furnished, market status, `staud_id`, `units_sold`, `number_of_views`, display picture.

---

## Admin

All models are registered in the Django admin at `/admin/`. Admins can:
- Manage campuses, companies, agents and listings
- Verify agents and set ratings
- Track and complete student orders
- Moderate blog posts (accept or reject) and comments
- Draft and publish newsletters to confirmed subscribers

---

## Troubleshooting

- **`no such table: accommodation_campus` on a fresh database:** `accommodation/serializers.py` queries campuses at import time. Comment out that line, run `migrate`, then restore it, or start from an existing database.
- **`ModuleNotFoundError: rest_framework` / `mptt` / `hitcount` / `markdown_deux`:** install the extra packages from step 3 of the installation.
- **Emails not sending:** check your SMTP credentials. For Gmail, enable 2FA and use an app password. For local testing, set `EMAIL_BACKEND = 'django.core.mail.backends.console.EmailBackend'`.
- **`mysqlclient` fails to install:** install the MySQL client headers (`libmysqlclient-dev` on Debian/Ubuntu), or remove it if you only use SQLite.

---

## Roadmap

- [ ] Move all secrets to environment variables
- [ ] Complete `requirements.txt`
- [ ] Re-enable the agent registration endpoint
- [ ] Wire the blog app into the URLconf
- [ ] Token/JWT authentication for mobile clients
- [ ] Online payments for bookings
- [ ] Automated tests and CI
- [ ] Docker setup and production deployment guide

---

## Author

**Emmanuel Ugwu**: [@EmmanuelHillary](https://github.com/EmmanuelHillary)

Contributions, issues and feature requests are welcome. Open an issue or submit a pull request.
