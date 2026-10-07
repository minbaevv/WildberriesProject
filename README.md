# WildberriesProject

An educational marketplace backend built with **Django REST Framework**.

The project includes authentication, a product catalog, reviews
and user-scoped shopping carts.

**This is an independent learning project, not an official Wildberries
product. It is not affiliated with or endorsed by Wildberries.**

## Features

- User registration, login and logout
- JWT authentication with SimpleJWT
- Categories and subcategories
- Product listing and detail views
- Product reviews
- Shopping carts and cart items
- User-scoped cart querysets
- Pagination for catalog endpoints

Features are described from the source code, not as verified
production behavior.

## Technology Stack

| Area | Technologies |
| --- | --- |
| Language | Python |
| Framework | Django |
| API | Django REST Framework |
| Authentication | SimpleJWT |
| Filtering | django-filter |
| Deployment configuration | Docker, Docker Compose, nginx |

A SQLite database file is included in the repository.
Use a fresh local database rather than publishing real user data.

## Project Structure

```text
WildberriesProject/
└── online_shop/
    ├── manage.py
    ├── store/              # Application and API logic
    ├── nginx/              # Reverse proxy configuration
    ├── Dockerfile
    ├── docker-compose.yml
    └── req.txt             # Python dependencies
```

## Local Setup

### 1. Clone the repository

```bash
git clone https://github.com/minbaevv/WildberriesProject.git
cd WildberriesProject
```

### 2. Create a virtual environment

```bash
python -m venv .venv
```

Activate it on Linux/macOS:

```bash
source .venv/bin/activate
```

Or on Windows PowerShell:

```powershell
.\.venv\Scripts\Activate.ps1
```

### 3. Install dependencies

```bash
cd online_shop
python -m pip install -r req.txt
```

### 4. Configure the environment

Review the Django settings and configure the required local
environment variables.

Use a new local secret key. Do not commit working credentials,
private uploads or real user data.

### 5. Apply migrations and start the server

```bash
python manage.py migrate
python manage.py runserver
```

Default development address:

```text
http://127.0.0.1:8000/
```

Check the project's URL configuration for API paths.
An API-only application does not need a frontend homepage.

These instructions are source-derived and still require
clean-environment verification.

## Known Issues

The reviewed implementation contains two configuration typos:

- `ProductListAPIView` uses `filters_backends` instead of
  `filter_backends`. The intended filtering, search and ordering
  configuration needs correction and testing.
- `ReViewViewSet` uses `permissions_classes` instead of
  `permission_classes`. The intended class-level permission policy
  is not applied through that misspelled attribute.

Global permission defaults must also be checked before drawing
conclusions about endpoint access.

## Development Priorities

- Correct the configuration attributes listed above
- Test anonymous and cross-user access to protected operations
- Verify ownership checks for review changes
- Test cart isolation and quantity validation
- Document environment variables in a safe `.env.example`
- Remove private configuration and real database contents from Git
- Verify Docker startup in a clean environment
- Add or extend automated tests and continuous integration

## Project Status

This repository demonstrates backend development practice.
It is not presented as a production-ready marketplace.

Authentication, permissions, filtering and deployment behavior
require further validation.

## Attribution and License

Retain attribution for any course, tutorial or external code used.
Document your own additions and changes.

Check rights to code, images and other assets before reuse.
No affiliation with the Wildberries brand is claimed.

## Author

**Kubanychbek Duishekeev**

[GitHub](https://github.com/minbaevv) ·
[LinkedIn](https://www.linkedin.com/in/kubanychbek-duishekeev-7b9872427/) ·
[Telegram](https://t.me/d_kubanychbek) ·
[Gmail](mailto:duishekeevkubanychbek@gmail.com)
