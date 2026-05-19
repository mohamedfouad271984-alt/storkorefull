# StoreKore — Production Installation Guide

> Full-featured, web-based Material & Inventory Management System  
> Built on **Laravel 11** · **PostgreSQL 16** · **Redis** · **Docker**

---

## Quick start (Docker)

```bash
git clone https://github.com/yourorg/storekore.git && cd storekore
cp .env.example .env          # fill in DB_PASSWORD, REDIS_PASSWORD, APP_URL
docker compose up -d          # builds and starts all containers
docker compose exec app php artisan key:generate
docker compose exec app php artisan migrate --seed
docker compose exec app php artisan storage:link
# Generate RSA keys (on your licence-issuing machine — see below)
docker compose exec app php artisan license:generate
# Visit http://localhost/license/activate and paste the key
```

---

## Requirements

| Component   | Minimum | Recommended |
|-------------|---------|-------------|
| PHP         | 8.2     | 8.3         |
| PostgreSQL  | 14      | 16          |
| Redis       | 6       | 7           |
| Node.js     | 18 LTS  | 20 LTS      |
| Composer    | 2.x     | latest      |
| OpenSSL     | 1.1.1   | 3.x         |

---

## Manual installation (bare metal / VPS)

### 1 — System packages (Ubuntu 24)

```bash
sudo apt update && sudo apt install -y \
    nginx redis-server postgresql-16 supervisor \
    php8.3-fpm php8.3-pgsql php8.3-xml php8.3-curl \
    php8.3-mbstring php8.3-zip php8.3-intl php8.3-bcmath \
    php8.3-redis php8.3-gd openssl nodejs npm
```

### 2 — Database

```bash
sudo -u postgres psql -c "CREATE USER storekore_user WITH PASSWORD 'change_me';"
sudo -u postgres psql -c "CREATE DATABASE storekore OWNER storekore_user;"
sudo -u postgres psql -c "GRANT ALL PRIVILEGES ON DATABASE storekore TO storekore_user;"
```

### 3 — Application

```bash
cd /var/www
git clone https://github.com/yourorg/storekore.git
cd storekore

composer install --no-dev --optimize-autoloader
npm ci && npm run build

cp .env.example .env
nano .env  # set APP_URL, DB_*, REDIS_*, MAIL_*

php artisan key:generate
php artisan migrate --force
php artisan db:seed --force
php artisan storage:link
php artisan optimize

chown -R www-data:www-data storage bootstrap/cache
chmod -R 775 storage bootstrap/cache
```

### 4 — RSA key pair (license signing)

```bash
mkdir -p storage/keys
openssl genrsa -out storage/keys/license_private.pem 4096
openssl rsa -in storage/keys/license_private.pem -pubout \
            -out storage/keys/license_public.pem
chmod 600 storage/keys/license_private.pem
```

> **IMPORTANT:** Back up `license_private.pem` to a secure vault.  
> Only `license_public.pem` is needed on the application server.  
> Never commit either file to version control.

### 5 — Nginx

```bash
cp docker/nginx/storekore.conf /etc/nginx/sites-available/storekore
ln -s /etc/nginx/sites-available/storekore /etc/nginx/sites-enabled/
# Edit server_name and SSL paths in the config
sudo nginx -t && sudo systemctl reload nginx
```

### 6 — Supervisor (queue + scheduler)

```bash
sudo cp docker/supervisor/supervisord.conf /etc/supervisor/conf.d/storekore.conf
# Edit paths if needed
sudo supervisorctl reread && sudo supervisorctl update
sudo supervisorctl start storekore-worker:*
sudo supervisorctl start storekore-scheduler
```

### 7 — First license key

```bash
php artisan license:generate \
  --name="Your Company" \
  --email="admin@yourcompany.com" \
  --tier=professional \
  --expires=2026-12-31
```

Copy the key and activate at `https://yourdomain.com/license/activate`.

### 8 — Default login

| Field    | Value                      |
|----------|----------------------------|
| Email    | admin@storekore.local      |
| Password | password                   |

**Change these immediately after first login.**

---

## Default users (seeder)

| Role      | Email                       | Password |
|-----------|-----------------------------|----------|
| Admin     | admin@storekore.local       | password |
| Manager   | manager@storekore.local     | password |
| Warehouse | warehouse@storekore.local   | password |
| Viewer    | viewer@storekore.local      | password |

---

## Environment variables

| Variable                    | Required | Description                                |
|-----------------------------|----------|--------------------------------------------|
| `APP_KEY`                   | Yes      | Laravel application key                    |
| `APP_URL`                   | Yes      | Full application URL with scheme           |
| `DB_CONNECTION`             | Yes      | Must be `pgsql`                            |
| `DB_*`                      | Yes      | PostgreSQL connection details              |
| `REDIS_HOST/PASSWORD/PORT`  | Yes      | Redis connection                           |
| `LICENSE_PUBLIC_KEY_PATH`   | Yes      | Path to RSA public key (.pem)              |
| `LICENSE_PRIVATE_KEY_PATH`  | Issuer   | Only on the license-issuing machine        |
| `MAIL_*`                    | Notifs   | SMTP config for email notifications        |
| `LICENSE_CACHE_TTL`         | No       | Seconds to cache license (default 3600)    |
| `LICENSE_EXPIRY_WARNING_DAYS` | No     | Banner warning threshold (default 30)      |

---

## Artisan commands

```bash
php artisan license:generate          # Generate a new signed license key
php artisan migrate --force           # Run migrations in production
php artisan db:seed --force           # Load sample/seed data
php artisan optimize                  # Cache config, routes, views
php artisan optimize:clear            # Clear all caches
php artisan queue:work redis          # Start queue worker
php artisan queue:restart             # Restart workers after deploy
php artisan schedule:run              # Run scheduled tasks (via cron)
php artisan storage:link              # Create public/storage symlink
php artisan tinker                    # Interactive REPL
```

---

## Zero-downtime deployment

```bash
git pull origin main
composer install --no-dev --optimize-autoloader
npm ci && npm run build
php artisan migrate --force
php artisan optimize
php artisan queue:restart
sudo systemctl reload php8.3-fpm
```

---

## Backup & restore

```bash
# Backup
pg_dump -Fc storekore > storekore_$(date +%Y%m%d).dump
tar -czf uploads_$(date +%Y%m%d).tar.gz storage/app/public/

# Restore
pg_restore -d storekore storekore_20250115.dump
tar -xzf uploads_20250115.tar.gz -C /var/www/storekore/
```

---

## Running tests

```bash
# Create test DB
createdb storekore_test
# Run tests
php artisan test
# Or with coverage
php artisan test --coverage
```

---

## License tiers

| Feature             | Starter | Professional | Enterprise |
|---------------------|:-------:|:------------:|:----------:|
| Max users           | 3       | 25           | ∞          |
| Max warehouses      | 1       | 5            | ∞          |
| Max items           | 500     | ∞            | ∞          |
| Purchase orders     | ✓       | ✓            | ✓          |
| Material requests   | —       | ✓            | ✓          |
| Reports & analytics | —       | ✓            | ✓          |
| REST API            | —       | ✓            | ✓          |
| Custom fields       | —       | —            | ✓          |
| Multi-company       | —       | —            | ✓          |

---

## Support

- Documentation: `storekore-docs.html` (included in this package)
- Issues: https://github.com/yourorg/storekore/issues
- Email: support@yourcompany.com
# storkorefull
