<p align="center">
  <img src="frontend/src/assets/logo-score-pack.png" alt="SCORE PACK" width="240" />
</p>

<h1 align="center">SCORE PACK</h1>

<p align="center">
  Investment project studies platform — public website and administration dashboard.
</p>

---

SCORE PACK is a Moroccan consulting firm (*bureau d'études*) specializing in investment
project studies. This repository contains the full-stack platform used to present the
firm's services and projects, collect quote requests and contact messages, and manage
all site content from a protected admin area.

The public interface and admin dashboard are in French.

## Table of contents

- [Overview](#overview)
- [Tech stack](#tech-stack)
- [Features](#features)
- [Project structure](#project-structure)
- [Requirements](#requirements)
- [Getting started](#getting-started)
  - [Backend (Laravel API)](#1-backend-laravel-api)
  - [Frontend (React SPA)](#2-frontend-react-spa)
  - [Default admin account](#default-admin-account)
- [Environment variables](#environment-variables)
- [Available scripts](#available-scripts)
- [API overview](#api-overview)
- [Email notifications](#email-notifications)
- [Testing and code style](#testing-and-code-style)
- [Production notes](#production-notes)

## Overview

The project is split into two independent applications:

| Application | Directory | Description |
| --- | --- | --- |
| API | `backend/` | Laravel 12 REST API with token authentication, database, file uploads and email notifications. |
| Web app | `frontend/` | React 19 single-page application containing both the public website and the admin dashboard. |

The frontend talks to the API using Axios. Authentication uses Laravel Sanctum personal
access tokens stored in `localStorage`; every admin request is sent with a
`Authorization: Bearer <token>` header.

## Tech stack

**Backend**

- PHP 8.2+ / Laravel 12
- Laravel Sanctum 4 (API tokens)
- SQLite by default (MySQL/PostgreSQL are also supported by Laravel)
- Eloquent models, form requests and API resources
- Blade email templates
- PHPUnit 11 and Laravel Pint

**Frontend**

- React 19 + Vite 8
- React Router 7
- Tailwind CSS 4
- Axios
- Recharts (dashboard charts)
- Lucide React (icons)
- ESLint

## Features

**Public website**

- Home page with services, key figures and featured projects
- About page (mission, vision, values, expertise)
- Services list and dynamic service detail pages
- Projects catalogue with category filters, search, sorting, grid/list views and pagination
- Quote request form (`Demander un devis`) with client-side and server-side validation
- Contact page with a functional contact form
- Public settings driven by the admin panel (company name, contact details, social links)
- Responsive layout and French content

**Admin dashboard** (`/admin`, protected)

- Dashboard with totals, recent quote requests, recent activity and project category distribution
- CRUD for services (including icon, order, status and rich detail content)
- CRUD for projects with image upload
- CRUD for news articles with image upload
- CRUD for users (create, update, activate/deactivate, change password)
- Quote request management: list, view, mark as read, update status, reply by email, delete
- Contact message management: list, view, mark as read, reply by email, delete
- Site settings management, including logo/favicon uploads and social media URLs
- Email notifications for new quote requests and contact messages

## Project structure

```text
score-pack1/
├── backend/                        # Laravel API
│   ├── app/
│   │   ├── Http/
│   │   │   ├── Controllers/Api/    # Public, auth, admin and dashboard controllers
│   │   │   ├── Middleware/         # EnsureAdmin middleware
│   │   │   └── Requests/           # Form request validation
│   │   └── Models/                 # User, Service, Project, News, QuoteRequest, ContactMessage, Setting
│   ├── config/                     # Laravel configuration
│   ├── database/
│   │   ├── migrations/             # Database schema
│   │   ├── seeders/                # Demo admin, services, projects, news and settings
│   │   └── database.sqlite         # Default local database
│   ├── resources/views/emails/     # Blade email templates
│   ├── routes/api.php              # All API routes
│   └── tests/                      # Feature and unit tests
└── frontend/                       # React + Vite application
    ├── src/
    │   ├── api/                    # Axios client and API resources
    │   ├── components/             # Shared UI components
    │   ├── context/                # Auth and toast providers
    │   ├── layouts/                # Visitor and admin layouts
    │   ├── pages/
    │   │   ├── admin/              # Admin dashboard pages
    │   │   └── visitor/            # Public site pages
    │   ├── App.jsx                 # Routes and public site composition
    │   └── main.jsx                # Application entry point
    └── vite.config.js
```

## Requirements

- PHP **8.2+** with the `pdo_sqlite` (or your database driver) extension
- [Composer](https://getcomposer.org/) 2
- Node.js **20.19+** (or 22.12+) and npm
- An SMTP account if you want real email delivery (optional for local development)

## Getting started

### 1. Backend (Laravel API)

```bash
cd backend

composer install
```

Create the environment file and application key:

```bash
# macOS / Linux
cp .env.example .env

# Windows (PowerShell / CMD)
copy .env.example .env
```

```bash
php artisan key:generate
```

The default configuration uses SQLite. Make sure the database file exists (create an
empty file if it is missing):

```bash
php -r "file_exists('database/database.sqlite') || touch('database/database.sqlite');"
```

Run the migrations and seed the demo data, expose uploaded files, then start the server:

```bash
php artisan migrate:fresh --seed
php artisan storage:link
php artisan serve
```

The API is now available at **http://localhost:8000/api** (health check:
`http://localhost:8000/up`).

> The seeder is idempotent (`updateOrCreate`), so `php artisan db:seed` can be re-run
> without duplicating the demo records. `migrate:fresh` drops all existing data.

### 2. Frontend (React SPA)

In a second terminal:

```bash
cd frontend
npm install
```

Create the environment file:

```bash
# macOS / Linux
cp .env.example .env

# Windows (PowerShell / CMD)
copy .env.example .env
```

Start the Vite development server:

```bash
npm run dev
```

Open **http://localhost:5173**. The public site is served at `/`, the login page at
`/login`, and the dashboard at `/admin`.

If your API runs on a different host or port, update `VITE_API_BASE_URL` in
`frontend/.env` and restart the dev server. Also set `FRONTEND_URL` in `backend/.env`
so the API's CORS configuration allows the frontend origin.

### Default admin account

The database seeder creates the following administrator:

```text
Email:    youssef.admin@scorepack.ma
Password: password
```

Change this password (or create a new admin and delete the demo account) before
deploying to any shared or production environment.

## Environment variables

### Backend (`backend/.env`)

The most relevant variables are:

| Variable | Purpose | Default |
| --- | --- | --- |
| `APP_URL` | Backend base URL | `http://localhost` |
| `FRONTEND_URL` | Allowed CORS origin for the SPA | `http://localhost:5173` |
| `DB_CONNECTION` | Database driver | `sqlite` |
| `FILESYSTEM_DISK` | Default filesystem disk | `local` |
| `MAIL_MAILER` | Mail transport (`log` is useful locally) | `smtp` |
| `MAIL_HOST`, `MAIL_PORT`, `MAIL_USERNAME`, `MAIL_PASSWORD`, `MAIL_ENCRYPTION` | SMTP credentials | — |
| `MAIL_FROM_ADDRESS`, `MAIL_FROM_NAME` | Sender identity | — |
| `ADMIN_EMAIL` | Recipient of new quote/contact notifications | — |

Uploaded images (projects, news, logo, favicon) are stored on the `public` disk, which
is why `php artisan storage:link` is required.

### Frontend (`frontend/.env`)

| Variable | Purpose | Default |
| --- | --- | --- |
| `VITE_API_BASE_URL` | Base URL of the Laravel API | `http://localhost:8000/api` |

## Available scripts

**Backend** (run from `backend/`)

```bash
php artisan serve          # Start the API server
php artisan migrate --seed # Apply migrations and seed demo data
php artisan storage:link   # Link public storage
php artisan test           # Run the PHPUnit test suite
./vendor/bin/pint          # Format PHP code with Laravel Pint
```

**Frontend** (run from `frontend/`)

```bash
npm run dev      # Start Vite with hot module replacement
npm run build    # Build for production into dist/
npm run preview  # Preview the production build
npm run lint     # Run ESLint
```

## API overview

All routes are prefixed with `/api`. Responses are JSON. Admin routes require a valid
Sanctum bearer token **and** an active user with the `admin` role.

**Public**

| Method | Endpoint | Description |
| --- | --- | --- |
| `GET` | `/services` | Active services (shortcut used by the home page) |
| `GET` | `/public/services` | Active services |
| `GET` | `/public/services/{slug}` | Service details |
| `GET` | `/public/projects` | Published projects |
| `GET` | `/public/news` | Published news |
| `GET` | `/public/news/{slug}` | News details |
| `GET` | `/public/settings` | Public site settings |
| `POST` | `/quote-requests` | Submit a quote request |
| `POST` | `/contact/messages` | Submit a contact message |
| `POST` | `/public/quote-requests` | Alias of the quote request endpoint |
| `POST` | `/public/contact-messages` | Alias of the contact endpoint |

Public write endpoints are rate limited.

**Authentication**

| Method | Endpoint | Description |
| --- | --- | --- |
| `POST` | `/auth/login` | Log in and receive a token |
| `GET` | `/auth/profile` | Current authenticated user |
| `POST` | `/auth/logout` | Revoke the current token |

**Admin** (bearer token required)

| Method | Endpoint | Description |
| --- | --- | --- |
| `GET` | `/admin/dashboard` | Dashboard statistics and recent activity |
| `GET/POST` | `/admin/services` | List / create services |
| `GET/PUT/PATCH/DELETE` | `/admin/services/{id}` | Show / update / delete a service |
| `GET/POST` | `/admin/projects` | List / create projects |
| `GET/PUT/PATCH/DELETE` | `/admin/projects/{id}` | Show / update / delete a project |
| `GET/POST` | `/admin/news` | List / create news |
| `GET/PUT/PATCH/DELETE` | `/admin/news/{id}` | Show / update / delete a news article |
| `GET/POST` | `/admin/users` | List / create users |
| `GET/PUT/PATCH/DELETE` | `/admin/users/{id}` | Show / update / delete a user |
| `GET` | `/admin/settings` | Read site settings |
| `PUT/PATCH` | `/admin/settings` | Update site settings |
| `GET` | `/admin/quote-requests` | List quote requests |
| `GET` | `/admin/quote-requests/{id}` | Show a quote request |
| `PATCH` | `/admin/quote-requests/{id}/read` | Mark as read |
| `PATCH` | `/admin/quote-requests/{id}/status` | Update status |
| `POST` | `/admin/quote-requests/{id}/reply` | Reply by email |
| `DELETE` | `/admin/quote-requests/{id}` | Delete a quote request |
| `GET` | `/admin/contact-messages` | List contact messages |
| `GET` | `/admin/contact-messages/{id}` | Show a contact message |
| `PATCH` | `/admin/contact-messages/{id}/read` | Mark as read |
| `POST` | `/admin/contact-messages/{id}/reply` | Reply by email |
| `DELETE` | `/admin/contact-messages/{id}` | Delete a contact message |

Project, news and settings create/update requests use `multipart/form-data` when
uploading images; the frontend sends updates with `_method=PUT/PATCH` method spoofing.

## Email notifications

Blade templates live in `backend/resources/views/emails/`:

- `contact-message` — notification sent to the admin when a contact form is submitted
- `contact-reply` — reply sent from the admin to a visitor
- `quote-request-notification` — notification sent to the admin for a new quote request
- `quote-request-reply` — reply sent from the admin to a quote requester

Emails are sent synchronously, so no queue worker is required. Configure the `MAIL_*`
and `ADMIN_EMAIL` variables in `backend/.env`. For local development, set
`MAIL_MAILER=log` to write emails to `backend/storage/logs/laravel.log` instead of
sending them.

## Testing and code style

Backend tests use an in-memory SQLite database and a fake mail transport:

```bash
cd backend
php artisan test
```

Format PHP code with Pint:

```bash
cd backend
./vendor/bin/pint
```

Lint the frontend:

```bash
cd frontend
npm run lint
```

## Production notes

1. Build the frontend with `npm run build` and deploy the generated `frontend/dist/`.
2. Point your web server's document root at `backend/public/`.
3. Set `APP_ENV=production`, `APP_DEBUG=false`, a strong `APP_KEY`, the production
   `FRONTEND_URL`, database and mail credentials.
4. Run `php artisan migrate --force`, `php artisan storage:link`, and cache the
   configuration/routes (`php artisan config:cache`, `php artisan route:cache`).
5. Change the seeded admin password, serve the app over HTTPS, and back up the database
   and uploaded files.

Make sure the storage and bootstrap cache directories are writable by the web server.
