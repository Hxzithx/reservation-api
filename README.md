# Universal Reservation API

A dynamic, industry-agnostic reservation and booking backend built with **Laravel** and **PostgreSQL**. It supports hotels, salons, spas, restaurants, equipment hire and more, with configurable services, resources, products and packages.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Language | PHP 8.4 |
| Framework | Laravel |
| Database | PostgreSQL 17 |
| Auth (optional) | Laravel Sanctum |
| Containers | Docker, Docker Compose, Nginx |
| DB Admin | pgAdmin 4 |

---

## Features

- **Services**: pricing (base, member, peak, group, deposit), availability, booking rules, custom booking questions
- **Resources**: one table for people (staff), rooms, equipment and time slots, each with type-specific fields
- **Bookings**: auto-generated reference, guest or account bookings, payment and billing details, reschedule, cancel, history, checkout
- **Products**: mini bar and add-on items with stock tracking
- **Order items**: products purchased during a booking, added to the final bill
- **Packages**: dynamic bundles of services, resources and products with free or discounted items
- **System settings**: company profile, branding, currency, bank details
- **Auto-generated `data` JSON column** on most tables for a full snapshot of each record

---

## Project Structure

```
app/
├── Http/Controllers/
│   ├── UserController.php
│   ├── BusinessController.php
│   ├── SystemSettingController.php
│   ├── ServiceController.php
│   ├── ResourceController.php
│   ├── BookingController.php
│   ├── ProductController.php
│   ├── OrderItemController.php
│   └── PackageController.php
├── Models/
├── Observers/
└── Policies/
database/
├── migrations/
└── seeders/
docker/
└── nginx/nginx.conf
routes/api.php
Dockerfile
docker-compose.yml
```

---

## Getting Started

### Option 1: Local setup

**Requirements:** PHP 8.4, Composer, PostgreSQL 17 (with `pdo_pgsql` and `pgsql` extensions enabled in `php.ini`)

```bash
# 1. Install dependencies
composer install

# 2. Environment file
cp .env.example .env
php artisan key:generate

# 3. Create the database (psql)
CREATE DATABASE reservation_api;

# 4. Configure .env (see below), then migrate and seed
php artisan migrate:fresh --seed

# 5. Start the server
php artisan serve
```

API base URL: `http://127.0.0.1:8000/api`

### Option 2: Docker

```bash
docker-compose up -d
docker exec -it reservation_app php artisan key:generate
docker exec -it reservation_app php artisan migrate:fresh --seed
```

| Service | URL |
|---|---|
| API | http://localhost:8000 |
| pgAdmin | http://localhost:5050 |

---

## Environment Variables

```env
APP_NAME="Reservation API"
APP_ENV=local
APP_DEBUG=true
APP_URL=http://localhost:8000

DB_CONNECTION=pgsql
DB_HOST=127.0.0.1        # use "postgres" when running with Docker
DB_PORT=5432
DB_DATABASE=reservation_api
DB_USERNAME=postgres
DB_PASSWORD=your_password
```

---

## Database Overview

| Table | Purpose |
|---|---|
| `users` | Admin, staff and customer records (role-based, no login) |
| `businesses` | Business profiles |
| `system_setting` | Global system configuration (single record) |
| `services` | Bookable services and their rules |
| `resources` | Staff, rooms, equipment, time slots |
| `resource_services` | Which resources provide which services |
| `bookings` | Customer reservations |
| `products` | Sellable items (mini bar, add-ons) |
| `order_items` | Products purchased against a booking |
| `packages` | Bundled offers |

### Resource types

`resource_type` is a real column; the type-specific fields are stored as columns that stay `null` for other types.

| Type | Specific fields |
|---|---|
| `person` | job title, qualification, years experience, languages, gender, bio, linked user |
| `room` | room type, floor, area, pricing model, min stay, amenities |
| `equipment` | category, brand/model, serial number, condition, hire rate, deposit |
| `timeslot` | slot category, virtual type, video link, max group size |

### Booking reference

Auto-generated on create in the format `XX-YYYY-NNNNN`, where `XX` comes from the service name and `NNNNN` is a sequence number.

### Package code

Auto-generated on create, for example `PKG-HO-2026-A3F9`.

---

## API Endpoints

All routes are prefixed with `/api`.

### Standard resources

```
GET|POST         /services
GET|PUT|DELETE   /services/{id}

GET|POST         /resources
GET|PUT|DELETE   /resources/{id}

GET|POST         /bookings
GET|PUT|DELETE   /bookings/{id}

GET|POST         /products
GET|PUT|DELETE   /products/{id}

GET|POST         /order-items
GET|PUT|DELETE   /order-items/{id}

GET|POST         /packages
GET|PUT|DELETE   /packages/{id}

GET|POST         /businesses
GET|PUT|DELETE   /businesses/{id}

GET|POST         /users
GET|PUT|DELETE   /users/{id}

GET|POST         /system-settings
PUT|DELETE       /system-settings/{id}
```

### Extra endpoints

| Method | Endpoint | Description |
|---|---|---|
| PATCH | `/bookings/{id}/status` | Update booking status |
| PATCH | `/bookings/{id}/cancel` | Cancel a booking |
| PATCH | `/bookings/{id}/reschedule` | Reschedule a booking |
| PATCH | `/bookings/{id}/checkout` | Complete booking and compute final bill |
| GET | `/bookings/history` | Filterable booking history |
| GET | `/bookings/available-slots` | Booked slots for a resource and date |
| POST | `/bookings/auto-allocate` | Find an available resource |
| PATCH | `/products/{id}/stock` | Update stock quantity |
| GET | `/products/low-stock` | Low or out-of-stock products |
| GET | `/order-items/booking/{id}` | Items and totals for a booking |
| PATCH | `/order-items/{id}/status` | Update order item status |
| GET | `/packages-active` | Currently valid packages |
| GET | `/users/role/{role}` | Users filtered by role |
| PATCH | `/users/{id}/toggle-status` | Activate or deactivate a user |

### Example request

```http
POST /api/products
Content-Type: application/json

{
  "business_id": 1,
  "name": "Arrack",
  "product_code": "ARR-001",
  "price": 1500,
  "tax_rate": 10,
  "stock_quantity": 50,
  "low_stock_alert": 10
}
```

---

## Billing Flow

```
Booking created
      ↓
Products purchased during stay → order_items (linked to booking_id, stock reduced)
      ↓
Checkout → total = service price + sum of order_items
```

---

## Authentication and Policies

Controllers are written for `auth:sanctum` and policy checks (`Gate::authorize`), but both are **commented out** for testing. To enable them:

1. Run `php artisan install:api`
2. Uncomment `new Middleware('auth:sanctum')` in each controller
3. Uncomment the `Gate::authorize(...)` lines
4. Register policies in `AppServiceProvider::boot()`

---

## Seeding

```bash
php artisan db:seed                              # run everything
php artisan db:seed --class=ServiceSeeder        # run one seeder
```

Order matters: users, businesses, system settings, services, resources, products, packages.

---

## Known Notes

- Some tables use `business_id` and others `company_id`. Keep column names, `$fillable` lists, validation rules and seeders consistent for each table.
- Foreign keys must be added with `$table->foreign(...)`. Chaining `->constrained()` on `unsignedBigInteger()` has no effect.
- PostgreSQL does not support `->after()`, so column order is controlled by the order in the create migration.
- Prefer `string` over `enum` for values that may change, since altering enums on PostgreSQL is awkward.
- The auto-populated `data` JSON column depends on model events firing. Verify it with `Model::first()->data` after seeding.

---

## Useful Commands

```bash
php artisan migrate:fresh --seed     # reset database and reseed
php artisan tinker                   # interactive shell
php artisan route:list               # list all routes
php artisan make:policy NamePolicy --model=Name
```

---

## License

Proprietary. All rights reserved.
