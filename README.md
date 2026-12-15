# Daala Fleet Management

An operations dashboard for managing drivers, customers, vehicles, service areas and revenue reports.

**Stack** · Laravel 8 · PHP 7.4

## Follow the code

- [`routes/admin.php`](routes/admin.php) groups administrative operations.
- [`routes/api.php`](routes/api.php) defines the application API.
- [`app/Http/Controllers/Admin/VehicleTypeReportController.php`](app/Http/Controllers/Admin/VehicleTypeReportController.php) builds reports by vehicle type.
- [`app/Http/Controllers/Admin/RevenueBreakDownReportController.php`](app/Http/Controllers/Admin/RevenueBreakDownReportController.php) handles revenue breakdowns.

## Local walkthrough

Use a fictional driver and two vehicle types. Follow a request from its API route into the administrative reports and compare how vehicle and revenue data are grouped.

## Development setup

Use a compatible PHP runtime with Composer and a disposable database. Review the project scripts before installing dependencies. Copy the example environment file only on a fresh checkout.

```sh
composer install
cp .env.example .env
php artisan key:generate
```

Point the local environment at the empty database. Use synthetic records and keep external services disconnected.

```sh
php artisan migrate
php artisan route:list
php artisan serve
```

Run `php artisan test` with a separate test database. Keep local credentials and database exports outside version control.
