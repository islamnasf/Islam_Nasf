# Islam_Nasf — Articles Site

A small Laravel 8 site for publishing articles: users register and log in, articles are added and read, and comments are stored per article.

## What it does

- Authentication with Laravel's built-in auth routes (register, login, password reset).
- Home page and an articles list.
- Add an article, view the list, and read a single article.
- Comments on articles.

## Tech stack

- PHP 7.3+ / 8.0, Laravel 8
- MySQL (see `.env.example`)
- Blade views
- Laravel Sanctum installed

## Main tables

`users`, `articles`, `comments`, plus the framework tables (`password_resets`, `failed_jobs`, `personal_access_tokens`).

## Getting started

```bash
composer install
cp .env.example .env
php artisan key:generate
# set the DB_* values in .env
php artisan migrate
php artisan serve
```

The article pages are the `add`, `view` and `read/{id}` routes; the rest is the standard `Auth::routes()` and `/home`.
