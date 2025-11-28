# Laravel + Vue.js CRUD Application

A full-stack CRUD (Create, Read, Update, Delete) application built with Laravel 10 (backend) and Vue.js 3 (frontend), using Vite as the build tool.

## 📋 Table of Contents

- [Features](#features)
- [Tech Stack](#tech-stack)
- [Prerequisites](#prerequisites)
- [Installation from Scratch](#installation-from-scratch)
- [Configuration](#configuration)
- [Running the Application](#running-the-application)
- [Usage](#usage)
- [Project Structure](#project-structure)
- [API Endpoints](#api-endpoints)
- [Troubleshooting](#troubleshooting)

## ✨ Features

- ✅ Full CRUD operations for Tasks
- 🎨 Modern UI with Bootstrap 5
- 🔄 Real-time data updates
- 📱 Responsive design
- 🚀 Fast and efficient API
- 💾 Database-driven with MySQL
- 🔒 Session-based authentication ready
- 🎯 RESTful API design

## 🛠 Tech Stack

### Backend
- **Laravel 10** - PHP framework
- **MySQL** - Database
- **RESTful API** - API architecture

### Frontend
- **Vue.js 3** - JavaScript framework
- **Bootstrap 5** - CSS framework
- **Axios** - HTTP client
- **Vite** - Build tool and dev server

## 📦 Prerequisites

Before you begin, ensure you have the following installed:

- **PHP** >= 8.1
- **Composer** - PHP dependency manager
- **Node.js** >= 16.x and **npm** - JavaScript runtime and package manager
- **MySQL** >= 5.7 or **MariaDB** >= 10.3
- **Git** (optional, for version control)

### Verify Installation

```bash
# Check PHP version
php -v

# Check Composer
composer --version

# Check Node.js and npm
node -v
npm -v

# Check MySQL
mysql --version
```

## 🚀 Installation from Scratch

Follow these steps to set up the project from scratch:

### Step 1: Create Project Directory

```bash
# Create a new directory for your project
mkdir lvtest
cd lvtest
```

### Step 2: Initialize Composer Project

```bash
# Initialize a new Composer project
composer init

# Or create composer.json manually with the following content
```

Create `composer.json`:

```json
{
    "name": "laravel/lvtest",
    "type": "project",
    "description": "Laravel + Vue CRUD Application",
    "require": {
        "php": "^8.1",
        "guzzlehttp/guzzle": "^7.2",
        "laravel/framework": "^10.10",
        "laravel/sanctum": "^3.2",
        "laravel/tinker": "^2.8"
    },
    "require-dev": {
        "fakerphp/faker": "^1.9.1",
        "laravel/pint": "^1.0",
        "mockery/mockery": "^1.4.4",
        "nunomaduro/collision": "^7.0",
        "phpunit/phpunit": "^10.1",
        "spatie/laravel-ignition": "^2.0"
    },
    "autoload": {
        "psr-4": {
            "App\\": "app/",
            "Database\\Factories\\": "database/factories/",
            "Database\\Seeders\\": "database/seeders/"
        }
    },
    "autoload-dev": {
        "psr-4": {
            "Tests\\": "tests/"
        }
    },
    "scripts": {
        "post-autoload-dump": [
            "Illuminate\\Foundation\\ComposerScripts::postAutoloadDump",
            "@php artisan package:discover --ansi"
        ]
    },
    "minimum-stability": "dev",
    "prefer-stable": true
}
```

### Step 3: Install PHP Dependencies

```bash
# Install all PHP dependencies
composer install
```

### Step 4: Initialize Node.js Project

```bash
# Initialize npm project
npm init -y
```

Create `package.json`:

```json
{
    "name": "lvtest",
    "version": "1.0.0",
    "description": "Laravel + Vue CRUD Application",
    "type": "module",
    "private": true,
    "scripts": {
        "dev": "vite",
        "build": "vite build",
        "watch": "vite build --watch"
    },
    "devDependencies": {
        "@vitejs/plugin-vue": "^4.5.0",
        "axios": "^1.6.0",
        "laravel-vite-plugin": "^1.0.0",
        "vite": "^5.0.0",
        "vue": "^3.3.4"
    }
}
```

### Step 5: Install Node.js Dependencies

```bash
# Install all Node.js dependencies
npm install
```

### Step 6: Create Environment File

```bash
# Copy the example environment file
cp .env.example .env

# Or create .env manually
```

Create `.env` file with the following content:

```env
APP_NAME=Laravel
APP_ENV=local
APP_KEY=
APP_DEBUG=true
APP_TIMEZONE=UTC
APP_URL=http://localhost

APP_LOCALE=en
APP_FALLBACK_LOCALE=en
APP_FAKER_LOCALE=en_US

DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=lvtest
DB_USERNAME=root
DB_PASSWORD=

SESSION_DRIVER=database
SESSION_LIFETIME=120

BROADCAST_CONNECTION=log
FILESYSTEM_DISK=local
QUEUE_CONNECTION=database

CACHE_STORE=database
CACHE_PREFIX=

MAIL_MAILER=log
MAIL_HOST=127.0.0.1
MAIL_PORT=2525
MAIL_USERNAME=null
MAIL_PASSWORD=null
MAIL_ENCRYPTION=null
MAIL_FROM_ADDRESS="hello@example.com"
MAIL_FROM_NAME="${APP_NAME}"
```

### Step 7: Generate Application Key

```bash
# Generate a unique application key
php artisan key:generate
```

### Step 8: Create Required Directories

```bash
# Create storage directories
mkdir -p storage/framework/cache/data
mkdir -p storage/framework/sessions
mkdir -p storage/framework/views
mkdir -p storage/logs
mkdir -p bootstrap/cache
```

### Step 9: Create Database

```bash
# Login to MySQL
mysql -u root -p

# Create database
CREATE DATABASE lvtest CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;

# Exit MySQL
exit;
```

Or using command line:

```bash
mysql -u root -p -e "CREATE DATABASE lvtest CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;"
```

### Step 10: Update Database Configuration

Edit `.env` file and update database credentials:

```env
DB_DATABASE=lvtest
DB_USERNAME=root
DB_PASSWORD=your_password_here
```

### Step 11: Run Migrations

```bash
# Create sessions table migration
php artisan session:table

# Run all migrations
php artisan migrate
```

This will create:
- `sessions` table (for session storage)
- `tasks` table (for our CRUD operations)
- `cache` table (for cache storage)
- `jobs` table (for queue jobs)
- `failed_jobs` table (for failed jobs)
- `password_reset_tokens` table (for password resets)
- `personal_access_tokens` table (for API tokens)

## ⚙️ Configuration

### Vite Configuration

The `vite.config.js` file is already configured. Make sure it looks like this:

```javascript
import { defineConfig } from 'vite';
import vue from '@vitejs/plugin-vue';
import { resolve } from 'path';
import laravel from 'laravel-vite-plugin';

export default defineConfig({
    plugins: [
        laravel({
            input: ['resources/js/app.js'],
            refresh: true,
        }),
        vue(),
    ],
    resolve: {
        alias: {
            '@': resolve(__dirname, 'resources/js'),
        },
    },
    server: {
        host: '0.0.0.0',
        port: 5173,
        hmr: {
            host: 'localhost',
        },
    },
});
```

### Laravel Configuration Files

Ensure these configuration files exist:
- `config/app.php` - Application configuration
- `config/database.php` - Database configuration
- `config/auth.php` - Authentication configuration
- `config/view.php` - View configuration
- `config/session.php` - Session configuration
- `config/cache.php` - Cache configuration
- `config/filesystems.php` - File system configuration
- `config/logging.php` - Logging configuration
- `config/queue.php` - Queue configuration
- `config/cors.php` - CORS configuration

## 🏃 Running the Application

You need to run **two servers** simultaneously:

### Terminal 1: Laravel Backend Server

```bash
# Start Laravel development server
php artisan serve
```

The server will start at: `http://localhost:8000`

### Terminal 2: Vite Development Server

```bash
# Start Vite development server
npm run dev
```

The Vite server will start at: `http://localhost:5173`

### Access the Application

Open your browser and navigate to:
```
http://localhost:8000
```

## 📖 Usage

### Creating a Task

1. Fill in the form at the top of the page:
   - **Title** (required): Enter a task title
   - **Description** (optional): Enter task description
   - **Status**: Select from Pending, In Progress, or Completed
2. Click **"Create Task"** button
3. The task will appear in the tasks list below

### Editing a Task

1. Click the **"Edit"** button next to any task
2. The form will populate with the task details
3. Modify the fields as needed
4. Click **"Update Task"** to save changes
5. Click **"Cancel"** to discard changes

### Deleting a Task

1. Click the **"Delete"** button next to any task
2. Confirm the deletion in the popup dialog
3. The task will be removed from the list

### Task Statuses

- **Pending** - Task is not yet started
- **In Progress** - Task is currently being worked on
- **Completed** - Task is finished

## 📁 Project Structure

```
lvtest/
├── app/
│   ├── Console/
│   │   └── Kernel.php
│   ├── Exceptions/
│   │   └── Handler.php
│   ├── Http/
│   │   ├── Controllers/
│   │   │   ├── Controller.php
│   │   │   └── TaskController.php
│   │   ├── Kernel.php
│   │   └── Middleware/
│   │       ├── Authenticate.php
│   │       ├── EncryptCookies.php
│   │       ├── HandleCors.php
│   │       ├── PreventRequestsDuringMaintenance.php
│   │       ├── RedirectIfAuthenticated.php
│   │       ├── TrimStrings.php
│   │       ├── TrustProxies.php
│   │       ├── ValidateSignature.php
│   │       └── VerifyCsrfToken.php
│   ├── Models/
│   │   ├── Task.php
│   │   └── User.php
│   └── Providers/
│       ├── AppServiceProvider.php
│       └── RouteServiceProvider.php
├── bootstrap/
│   ├── app.php
│   └── cache/
├── config/
│   ├── app.php
│   ├── auth.php
│   ├── cache.php
│   ├── cors.php
│   ├── database.php
│   ├── filesystems.php
│   ├── logging.php
│   ├── queue.php
│   ├── session.php
│   └── view.php
├── database/
│   └── migrations/
│       ├── 2024_01_01_000000_create_tasks_table.php
│       └── 2025_11_27_170200_create_sessions_table.php
├── public/
│   └── index.php
├── resources/
│   ├── js/
│   │   ├── App.vue
│   │   ├── app.js
│   │   └── bootstrap.js
│   └── views/
│       └── app.blade.php
├── routes/
│   ├── api.php
│   ├── console.php
│   └── web.php
├── storage/
│   ├── framework/
│   │   ├── cache/
│   │   ├── sessions/
│   │   └── views/
│   └── logs/
├── .env
├── .env.example
├── .gitignore
├── artisan
├── composer.json
├── package.json
├── README.md
└── vite.config.js
```

## 🔌 API Endpoints

The application provides the following RESTful API endpoints:

### Get All Tasks
```
GET /api/tasks
```
**Response:**
```json
[
    {
        "id": 1,
        "title": "Sample Task",
        "description": "Task description",
        "status": "pending",
        "created_at": "2024-01-01T00:00:00.000000Z",
        "updated_at": "2024-01-01T00:00:00.000000Z"
    }
]
```

### Create a Task
```
POST /api/tasks
```
**Request Body:**
```json
{
    "title": "New Task",
    "description": "Task description",
    "status": "pending"
}
```
**Response:** Created task object (201 status)

### Get a Single Task
```
GET /api/tasks/{id}
```
**Response:** Task object

### Update a Task
```
PUT /api/tasks/{id}
PATCH /api/tasks/{id}
```
**Request Body:**
```json
{
    "title": "Updated Task",
    "description": "Updated description",
    "status": "in_progress"
}
```
**Response:** Updated task object

### Delete a Task
```
DELETE /api/tasks/{id}
```
**Response:**
```json
{
    "message": "Task deleted successfully"
}
```

## ❌ Common Errors and Why They Happened

This section explains the errors you might encounter and their root causes:

### Error 1: "Cannot find path '.env.example'"

**Why it happened:**
- The project was created manually without using `laravel new` command
- `.env.example` file wasn't created during manual setup
- Laravel expects this file to exist for environment configuration

**Solution:**
```bash
# Create .env.example manually or copy from Laravel installation
cp .env.example .env
php artisan key:generate
```

### Error 2: "Could not open input file: artisan"

**Why it happened:**
- The `artisan` file is Laravel's command-line interface entry point
- When creating project manually, this file wasn't included
- Without it, you can't run `php artisan` commands

**Solution:**
- Created `artisan` file with proper Laravel bootstrap code

### Error 3: "Method Illuminate\Foundation\Application::configure does not exist"

**Why it happened:**
- Used Laravel 11 syntax (`Application::configure()`) in `bootstrap/app.php`
- But the project uses Laravel 10, which has different bootstrap structure
- Laravel 10 uses traditional singleton binding instead of the new configure method

**Solution:**
- Updated `bootstrap/app.php` to use Laravel 10 syntax with singleton bindings

### Error 4: "Trying to access array offset on value of type null" in HandleCors

**Why it happened:**
- Custom CORS middleware was trying to access response headers
- Response might be null in some edge cases
- Better to use Laravel's built-in CORS middleware

**Solution:**
- Switched to Laravel's built-in `\Illuminate\Http\Middleware\HandleCors::class`
- Configured CORS in `config/cors.php`

### Error 5: "Method Illuminate\Foundation\Application::handleRequest does not exist"

**Why it happened:**
- Used Laravel 11 syntax in `public/index.php`
- Laravel 10 uses HTTP Kernel to handle requests, not direct `handleRequest()` method
- The application instance doesn't have `handleRequest()` in Laravel 10

**Solution:**
- Updated `public/index.php` to use HTTP Kernel pattern:
  ```php
  $kernel = $app->make(Kernel::class);
  $response = $kernel->handle($request);
  $response->send();
  ```

### Error 6: "FileViewFinder::__construct(): Argument #2 ($paths) must be of type array, null given"

**Why it happened:**
- Missing `config/view.php` configuration file
- Laravel's ViewServiceProvider tries to create FileViewFinder with view paths
- Without the config file, paths are null, causing the error

**Solution:**
- Created `config/view.php` with proper view paths configuration

### Error 7: "Auth guard [] is not defined"

**Why it happened:**
- Missing `config/auth.php` configuration file
- Laravel's authentication system requires guards and providers to be defined
- Without this config, Laravel can't resolve authentication guards

**Solution:**
- Created `config/auth.php` with default guards and providers
- Created `app/Models/User.php` model (required by auth config)

### Error 8: "Table 'lvtest.sessions' doesn't exist"

**Why it happened:**
- Session driver was set to `database` in `.env`
- But the sessions table migration wasn't run
- Laravel tries to store sessions in database but table doesn't exist

**Solution:**
```bash
php artisan session:table
php artisan migrate
```

### Error 9: "Vite manifest not found"

**Why it happened:**
- Vite development server wasn't running
- Laravel's `@vite()` directive looks for `manifest.json` in `public/build/`
- This file is only created when Vite is running or after building assets

**Solution:**
```bash
# Start Vite dev server
npm run dev

# Or build for production
npm run build
```

### Error 10: "laravel-vite-plugin resolved to an ESM file. ESM file cannot be loaded by require"

**Why it happened:**
- `laravel-vite-plugin` is an ES Module (ESM) only package
- Node.js was trying to load it with CommonJS `require()`
- `package.json` didn't specify `"type": "module"`

**Solution:**
- Added `"type": "module"` to `package.json`
- This tells Node.js to treat all `.js` files as ES modules

### Error 11: "The bootstrap/cache directory must be present and writable"

**Why it happened:**
- Laravel needs `bootstrap/cache` directory for caching service providers
- This directory wasn't created during manual setup
- Laravel can't bootstrap without it

**Solution:**
```bash
mkdir -p bootstrap/cache
mkdir -p storage/framework/cache/data
mkdir -p storage/framework/sessions
mkdir -p storage/framework/views
mkdir -p storage/logs
```

### Error 12: Missing Configuration Files

**Why it happened:**
- When creating Laravel project manually, all config files must be created
- Laravel expects these files to exist:
  - `config/view.php` - View paths
  - `config/auth.php` - Authentication
  - `config/filesystems.php` - File storage
  - `config/logging.php` - Logging
  - `config/session.php` - Sessions
  - `config/cache.php` - Caching
  - `config/queue.php` - Queues

**Solution:**
- Created all missing configuration files with proper defaults

## 🐛 Troubleshooting

### Issue: "Vite manifest not found"

**Solution:**
- Make sure Vite dev server is running: `npm run dev`
- Check that `vite.config.js` is properly configured
- Clear Laravel cache: `php artisan config:clear`

### Issue: "Database connection failed"

**Solution:**
- Verify database credentials in `.env`
- Ensure MySQL service is running
- Check that database exists: `mysql -u root -p -e "SHOW DATABASES;"`
- Test connection: `php artisan tinker` then `DB::connection()->getPdo();`

### Issue: "Table doesn't exist"

**Solution:**
- Run migrations: `php artisan migrate`
- Check migration status: `php artisan migrate:status`
- If needed, refresh migrations: `php artisan migrate:fresh`

### Issue: "Class not found" or "Service provider not found"

**Solution:**
- Clear and regenerate autoload files: `composer dump-autoload`
- Clear config cache: `php artisan config:clear`
- Clear all caches: `php artisan cache:clear && php artisan config:clear && php artisan route:clear`

### Issue: "npm install fails"

**Solution:**
- Delete `node_modules` and `package-lock.json`
- Clear npm cache: `npm cache clean --force`
- Reinstall: `npm install`

### Issue: "Port already in use"

**Solution:**
- Change Laravel port: `php artisan serve --port=8001`
- Change Vite port in `vite.config.js`:
  ```javascript
  server: {
      port: 5174,
  }
  ```

### Issue: "CORS errors"

**Solution:**
- Check `config/cors.php` configuration
- Ensure `HandleCors` middleware is in `app/Http/Kernel.php`
- Verify API routes are prefixed with `/api`

## 📝 Development Commands

```bash
# PHP Commands
php artisan serve              # Start Laravel server
php artisan migrate             # Run database migrations
php artisan migrate:status      # Check migration status
php artisan route:list          # List all routes
php artisan config:clear        # Clear configuration cache
php artisan cache:clear         # Clear application cache
php artisan tinker              # Open Laravel REPL

# Node.js Commands
npm run dev                     # Start Vite dev server
npm run build                   # Build for production
npm run watch                   # Watch and rebuild on changes

# Composer Commands
composer install                # Install PHP dependencies
composer update                 # Update PHP dependencies
composer dump-autoload          # Regenerate autoload files
```

## 🚀 Production Deployment

### Build Frontend Assets

```bash
npm run build
```

This creates optimized production assets in `public/build/`.

### Optimize Laravel

```bash
php artisan config:cache
php artisan route:cache
php artisan view:cache
```

### Environment Setup

1. Set `APP_ENV=production` in `.env`
2. Set `APP_DEBUG=false` in `.env`
3. Ensure `APP_KEY` is set
4. Configure production database
5. Set up proper web server (Apache/Nginx)

## 📄 License

This project is open-sourced software licensed under the [MIT license](https://opensource.org/licenses/MIT).

## 🤝 Contributing

Contributions, issues, and feature requests are welcome!

## 👤 Author

Created as a learning project for Laravel + Vue.js CRUD operations.

---

**Happy Coding! 🎉**
