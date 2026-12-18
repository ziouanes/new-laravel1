# Client Manager (Laravel + AJAX)

A small Laravel 10 application for managing a list of clients. All create, edit and delete operations run through jQuery AJAX requests, so the client table updates without reloading the page.

## Features

- List all clients in a table (name, position, email, mobile)
- Add a client through a form validated on the server (all fields required)
- Load a client's data into an edit form and save the changes
- Delete a client
- New and updated rows are rendered by Blade partials and inserted into the table via AJAX
- CSRF token sent with every AJAX request

## Tech Stack

- PHP 8.1+
- Laravel 10
- Blade, Bootstrap, jQuery 3.4 (AJAX)
- Vite (laravel-vite-plugin)
- MySQL (or any database supported by Laravel)

## Project Structure

The Laravel application lives in the `project-name/` folder:

```
project-name/
├── app/
│   ├── client.php                              # Client model
│   └── Http/Controllers/clientcontrollerr.php  # CRUD controller
├── database/migrations/
│   └── 2020_10_19_000405_create_clients_table.php
├── resources/views/
│   ├── client.blade.php    # Main page: form, table and AJAX scripts
│   ├── row.blade.php       # Table row returned after creating a client
│   └── row_edit.blade.php  # Table row returned after updating a client
└── routes/web.php
```

## Getting Started

### Prerequisites

- PHP 8.1 or later and Composer
- Node.js and npm
- A MySQL database

### Installation

```bash
cd project-name
composer install
cp .env.example .env
php artisan key:generate
```

Set your database connection in `.env`, then create the tables:

```bash
php artisan migrate
```

Install front-end dependencies and start the server:

```bash
npm install
npm run dev
php artisan serve
```

Open http://localhost:8000.

## Usage

| Method | Route                | Description                                   |
|--------|----------------------|-----------------------------------------------|
| GET    | `/`                  | Client page with the form and the client list |
| POST   | `/store`             | Create a client, returns the new table row    |
| GET    | `/edit-client/{id}`  | Return a client's data as JSON                |
| POST   | `/update`            | Update a client, returns the updated row      |
| GET    | `/delete-client/{id}`| Delete a client, returns a JSON confirmation  |
