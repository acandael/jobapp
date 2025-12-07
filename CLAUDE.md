# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Pixel Positions is a Laravel 12 application with a SQLite database, using Tailwind CSS 4.x for styling and Vite for asset bundling. This is a job board application in early development stage.

## Development Commands

### Initial Setup
```bash
composer run setup
```
Runs complete setup: installs dependencies, creates `.env`, generates app key, runs migrations, installs npm packages, and builds assets.

### Development Server
```bash
composer run dev
```
Starts concurrent processes:
- PHP dev server on port 8000
- Queue worker with 1 retry
- Laravel Pail (log viewer)
- Vite dev server for hot module replacement

All processes are color-coded and will terminate together when stopped.

### Testing
```bash
composer run test
# Or directly:
php artisan test
# Using Pest:
vendor/bin/pest
# Run specific test file:
vendor/bin/pest tests/Feature/ExampleTest.php
```

This project uses Pest PHP for testing. Tests are located in `tests/Feature` and `tests/Unit`.

### Code Quality
```bash
vendor/bin/pint
# Check without fixing:
vendor/bin/pint --test
```

Laravel Pint is configured for code style enforcement.

### Asset Compilation
```bash
npm run dev    # Development with hot reload
npm run build  # Production build
```

### Database
```bash
php artisan migrate           # Run migrations
php artisan migrate:fresh     # Drop all tables and re-run migrations
php artisan migrate:rollback  # Rollback last migration
php artisan db:seed          # Run seeders
```

Uses SQLite by default (`database/database.sqlite`). Test suite uses in-memory SQLite.

## Architecture

### Frontend Stack
- **Tailwind CSS 4.x**: Custom configuration in `resources/css/app.css` with `@theme` directive
- **Vite**: Build tool configured with Laravel plugin and Tailwind plugin
- **Blade Components**: Layout component at `resources/views/components/layout.blade.php`
- Assets use `@vite()` directive for proper bundling and HMR

### Backend Structure
- **Laravel 12**: Latest framework version (requires PHP 8.2+)
- **Database**: SQLite for development, migrations in `database/migrations/`
- **Testing**: Pest PHP with Laravel plugin
- **Queue**: Database driver (jobs stored in database)
- **Cache/Session**: Database driver

### Key Directories
- `app/Models/`: Eloquent models
- `app/Http/Controllers/`: Controllers
- `resources/views/`: Blade templates (using component-based layout)
- `resources/css/app.css`: Tailwind entry point with custom theme
- `resources/js/`: JavaScript entry points
- `routes/web.php`: Web routes
- `database/migrations/`: Database migrations
- `database/seeders/`: Database seeders
- `tests/`: Pest PHP tests (Feature and Unit)

### Tailwind CSS Configuration
Tailwind 4.x uses CSS-based configuration in `resources/css/app.css`:
- `@source` directives specify which files to scan for classes
- `@theme` directive defines custom design tokens
- Custom font family: 'Instrument Sans'

### Testing Configuration
- Pest extends `Tests\TestCase` for Feature tests
- Test environment uses in-memory SQLite
- Custom expectations can be added in `tests/Pest.php`
- RefreshDatabase trait is commented out but available

## Important Notes

- The project uses **Herd** for local development (based on directory path)
- Composer scripts use `concurrently` for running multiple processes
- Queue jobs default to 1 try (`--tries=1`)
- No authentication scaffolding is currently configured (User model exists but routes not defined)
- Laravel Pail is included for real-time log monitoring during development
