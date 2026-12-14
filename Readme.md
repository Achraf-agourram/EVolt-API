# EVolt API

EVolt API is a RESTful Laravel backend for discovering EV charging stations and managing reservations, with full unit tests for all features.

![EVolt API architecture](evolt-api-diagram.png)

## Features

- Register, log in, and authenticate with Laravel Sanctum
- Search stations by city and location
- Create, update, cancel, and view reservation history
- Prevent overlapping reservations
- Manage stations and connector types as an administrator
- View administrative statistics
- Update reservation and station states through Laravel queued jobs

## Tech Stack

- Laravel 12
- PHP 8.2+
- Laravel Sanctum
- PostgreSQL
- Laravel Queue
- Pest PHP

## Getting Started

Requirements: PHP 8.2+, Composer, Node.js, and PostgreSQL.

```bash
cd laravel

composer install
```

Create `laravel/.env` from a Laravel environment template, configure your PostgreSQL connection, and generate an application key:

```bash
php artisan key:generate
```

Configure the database and queue settings in `laravel/.env`, then run:

```bash
php artisan migrate
php artisan db:seed
php artisan serve
```

Start the queue worker in a separate terminal:

```bash
php artisan queue:work
```

The API is available at `http://127.0.0.1:8000/api`.

## API

Public endpoints:

- `POST /api/register`
- `POST /api/login`

Authenticated endpoints:

- `POST /api/logout`
- `GET /api/stations`
- `POST /api/book`
- `PUT /api/reservations/{id}`
- `PATCH /api/reservations/{id}/cancel`
- `GET /api/history`

Administrator endpoints:

- `POST /api/station`
- `PATCH /api/station/{id}`
- `DELETE /api/station/{id}`
- `GET /api/admin/statistics`

Full Postman documentation:
https://wabzafakhouya-4069806.postman.co/workspace/6ecbe70f-7cfa-494b-8067-d3698e981547/documentation/53176850-cae50c81-daee-46e8-832f-a8ec933cb719

## Testing

The project includes automated unit and feature tests written with Pest PHP.

```bash
cd laravel
php artisan test
```
