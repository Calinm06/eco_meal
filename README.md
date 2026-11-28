# EcoMeal

A Symfony web app for reducing food waste. Local businesses list surplus food packages at a discount, and consumers can browse, filter and order them.

## Features

- Role-based authentication: `ADMIN`, `BUSINESS`, `CONSUMER`
- **Business**: manage packages, upload images, view statistics (orders, revenue, top category)
- **Consumer**: browse and filter packages, place/cancel orders, edit profile
- **Admin**: manage categories, business types, businesses and consumers

## Tech Stack

- PHP 8.2+, Symfony 7.4
- Doctrine ORM 3 + Migrations, MySQL
- Twig + Bootstrap 5

## Getting Started

Requirements: PHP 8.2+, Composer, MySQL

```bash
git clone <repo-url> eco_meal
cd eco_meal
composer install
```

Set `DATABASE_URL` in `.env`, then:

```bash
php bin/console doctrine:database:create
php bin/console doctrine:migrations:migrate
php bin/console doctrine:fixtures:load
symfony serve
```

The app runs at `http://localhost:8000` (the root page is the login screen).

## Demo Accounts

| Role | Email | Password |
|---|---|---|
| Admin | `admin@example.com` | `password123` |
| Business | `business@example.com` | `password123` |
| Consumer | `consumer@example.com` | `password123` |

## Useful Commands

```bash
php bin/console app:packages:add-discount   # apply a discount to a package
php bin/console app:delete-all-packages     # delete all packages (scheduled)
```

## Project Structure

```
src/Controller   # web controllers
src/Entity       # Doctrine entities (User, Business, Consumer, Package, Order...)
src/Form         # Symfony forms
src/Repository   # custom queries
src/Command      # scheduled CLI commands
src/DataFixtures # demo data
templates/       # Twig templates
migrations/      # database migrations
```
