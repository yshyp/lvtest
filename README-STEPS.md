# Laravel + Vue CRUD - Quick Setup Guide

## Prerequisites Check

```bash
php -v          # Should be >= 8.1
composer --version
node -v         # Should be >= 16.x
npm -v
mysql --version
```

## Step-by-Step Installation

### Step 1: Create Project Directory
```bash
mkdir lvtest
cd lvtest
```

### Step 2: Install PHP Dependencies
```bash
composer install
```

### Step 3: Install Node Dependencies
```bash
npm install
```

### Step 4: Create Environment File
```bash
cp .env.example .env
```

### Step 5: Generate Application Key
```bash
php artisan key:generate
```

### Step 6: Create Required Directories
```bash
mkdir -p bootstrap/cache
mkdir -p storage/framework/cache/data
mkdir -p storage/framework/sessions
mkdir -p storage/framework/views
mkdir -p storage/logs
```

### Step 7: Create Database
```bash
mysql -u root -p -e "CREATE DATABASE lvtest CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;"
```

### Step 8: Update .env File
Edit `.env` and set:
```env
DB_DATABASE=lvtest
DB_USERNAME=root
DB_PASSWORD=your_password
```

### Step 9: Run Migrations
```bash
php artisan session:table
php artisan migrate
```

### Step 10: Start Laravel Server (Terminal 1)
```bash
php artisan serve
```
Server runs at: `http://localhost:8000`

### Step 11: Start Vite Server (Terminal 2)
```bash
npm run dev
```
Server runs at: `http://localhost:5173`

### Step 12: Open Browser
Navigate to: `http://localhost:8000`

## Quick Commands Reference

```bash
# PHP Commands
php artisan serve              # Start Laravel
php artisan migrate            # Run migrations
php artisan config:clear       # Clear config cache
php artisan cache:clear       # Clear cache

# Node Commands
npm run dev                    # Start Vite dev server
npm run build                  # Build for production
npm install                    # Install dependencies
```

## Troubleshooting Quick Fixes

```bash
# Missing APP_KEY
php artisan key:generate

# Missing tables
php artisan migrate

# Vite manifest error
npm run dev

# Clear all caches
php artisan config:clear
php artisan cache:clear
php artisan route:clear
```

## Project Structure

```
lvtest/
├── app/Http/Controllers/TaskController.php
├── app/Models/Task.php
├── database/migrations/
├── resources/js/App.vue
├── routes/api.php
└── routes/web.php
```

## API Endpoints

- `GET /api/tasks` - Get all tasks
- `POST /api/tasks` - Create task
- `GET /api/tasks/{id}` - Get task
- `PUT /api/tasks/{id}` - Update task
- `DELETE /api/tasks/{id}` - Delete task

## Usage

1. **Create Task**: Fill form → Click "Create Task"
2. **Edit Task**: Click "Edit" → Modify → Click "Update Task"
3. **Delete Task**: Click "Delete" → Confirm

---

**That's it! Your Laravel + Vue CRUD app is ready! 🚀**

