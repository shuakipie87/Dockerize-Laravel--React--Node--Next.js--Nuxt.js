# Laravel 12 Docker Setup

This guide will walk you through installing Laravel 12 inside Docker using Docker Compose.

## Prerequisites

Before you begin, ensure you have the following installed on your system:

- **Docker Desktop** (for Windows/Mac) or **Docker Engine** (for Linux)
- **Docker Compose** (usually included with Docker Desktop)
- **Git** (optional, for version control)

### Verify Docker Installation

Open your terminal and run:

```bash
docker --version
docker-compose --version
```

You should see version numbers for both commands. If not, please install Docker first.

## Step-by-Step Installation Guide

### Step 1: Clone or Navigate to Project Directory

If you're starting fresh, navigate to your project directory:

```bash
cd C:\D-drive-94828\Laravel\laravel-docker
```

### Step 2: Check Docker Setup Files

Ensure you have the following files in your project directory:

- `docker-compose.yml` - Docker Compose configuration
- `Dockerfile` - PHP container configuration
- `nginx/default.conf` - Nginx server configuration

### Step 3: Build Docker Containers

Build the Docker containers for the first time:

```bash
docker-compose build
```

This will:
- Download the PHP 8.3-FPM image
- Install system dependencies and PHP extensions
- Set up Composer
- Configure the container environment

**Note:** This may take a few minutes on the first run as it downloads images and builds the container.

### Step 4: Start Docker Containers

Start all containers (app, web, and database):

```bash
docker-compose up -d
```

The `-d` flag runs containers in detached mode (in the background).

Verify containers are running:

```bash
docker-compose ps
```

You should see three containers running:
- `laravel_app` (PHP-FPM)
- `nginx_server` (Nginx)
- `mysql_db` (MySQL)

### Step 5: Create Laravel 12 Project

Now, create a new Laravel 12 project inside the Docker container:

```bash
docker-compose exec app composer create-project laravel/laravel .
```

**Important:** If you see a warning about the directory not being empty, you have two options:

**Option A:** Install Laravel in the current directory (recommended for new projects):
```bash
docker-compose exec app composer create-project laravel/laravel . --prefer-dist
```

**Option B:** Install Laravel in a temporary directory and move files:
```bash
docker-compose exec app composer create-project laravel/laravel temp-laravel
docker-compose exec app sh -c "mv temp-laravel/* temp-laravel/.* . 2>/dev/null || true"
docker-compose exec app rm -rf temp-laravel
```

### Step 6: Set Proper Permissions

Set the correct permissions for Laravel:

```bash
docker-compose exec app chown -R www-data:www-data /var/www
docker-compose exec app chmod -R 755 /var/www
docker-compose exec app chmod -R 775 /var/www/storage
docker-compose exec app chmod -R 775 /var/www/bootstrap/cache
```

### Step 7: Configure Environment File

Copy the example environment file:

```bash
docker-compose exec app cp .env.example .env
```

Edit the `.env` file with your database credentials. The database configuration should match the `docker-compose.yml` settings:

```env
DB_CONNECTION=mysql
DB_HOST=db
DB_PORT=3306
DB_DATABASE=laravel
DB_USERNAME=laravel
DB_PASSWORD=secret
```

You can edit the `.env` file directly on your host machine, or use:

```bash
docker-compose exec app nano .env
```

### Step 8: Generate Application Key

Generate the application encryption key:

```bash
docker-compose exec app php artisan key:generate
```

### Step 9: Run Database Migrations

Run the initial database migrations:

```bash
docker-compose exec app php artisan migrate
```

### Step 10: Install Node Dependencies (Optional)

If you need to compile frontend assets:

```bash
docker-compose exec app npm install
docker-compose exec app npm run build
```

### Step 11: Verify Installation

Check that all services are running:

```bash
docker-compose ps
```

You should see all three containers with "Up" status.

### Step 12: Access Your Laravel Application

Open your web browser and navigate to:

```
http://localhost
```

You should see the Laravel welcome page!

## Project Structure

```
laravel-docker/
├── docker-compose.yml      # Docker Compose configuration
├── Dockerfile              # PHP container configuration
├── nginx/
│   └── default.conf        # Nginx server configuration
├── app/                    # Laravel application code
├── config/                 # Laravel configuration files
├── database/               # Database migrations and seeders
├── public/                 # Public web root
├── resources/              # Views, assets, etc.
├── routes/                 # Application routes
├── storage/                # Storage directory
└── .env                    # Environment configuration
```

## Useful Docker Commands

### View Logs

View logs from all containers:
```bash
docker-compose logs
```

View logs from a specific container:
```bash
docker-compose logs app
docker-compose logs web
docker-compose logs db
```

Follow logs in real-time:
```bash
docker-compose logs -f
```

### Execute Commands in Containers

Run Artisan commands:
```bash
docker-compose exec app php artisan [command]
```

Access container shell:
```bash
docker-compose exec app bash
docker-compose exec db bash
```

Run Composer commands:
```bash
docker-compose exec app composer [command]
```

### Stop and Start Containers

Stop all containers:
```bash
docker-compose stop
```

Start stopped containers:
```bash
docker-compose start
```

Stop and remove containers (data preserved):
```bash
docker-compose down
```

Stop and remove containers with volumes (⚠️ deletes database data):
```bash
docker-compose down -v
```

### Rebuild Containers

If you make changes to the Dockerfile or docker-compose.yml:
```bash
docker-compose build --no-cache
docker-compose up -d
```

## Database Access

### Connect to MySQL Database

From your host machine, you can connect to the MySQL database:

**Host:** `localhost`  
**Port:** `3306` (if exposed) or access from within Docker network  
**Database:** `laravel`  
**Username:** `laravel`  
**Password:** `secret`  
**Root Password:** `root`

Connect via MySQL client:
```bash
docker-compose exec db mysql -u laravel -psecret laravel
```

Or using root:
```bash
docker-compose exec db mysql -u root -proot
```

## Common Laravel Commands

### Clear Cache
```bash
docker-compose exec app php artisan cache:clear
docker-compose exec app php artisan config:clear
docker-compose exec app php artisan route:clear
docker-compose exec app php artisan view:clear
```

### Run Migrations
```bash
docker-compose exec app php artisan migrate
docker-compose exec app php artisan migrate:fresh
docker-compose exec app php artisan migrate:refresh --seed
```

### Create Models, Controllers, etc.
```bash
docker-compose exec app php artisan make:model ModelName
docker-compose exec app php artisan make:controller ControllerName
docker-compose exec app php artisan make:migration create_table_name
```

## Troubleshooting

### Port Already in Use

If port 80 is already in use, edit `docker-compose.yml` and change the port mapping:

```yaml
ports:
  - "8080:80"  # Change to use port 8080 instead
```

Then access the application at `http://localhost:8080`

### Permission Denied Errors

If you encounter permission errors:

```bash
docker-compose exec app chown -R www-data:www-data /var/www
docker-compose exec app chmod -R 755 /var/www
docker-compose exec app chmod -R 775 /var/www/storage
docker-compose exec app chmod -R 775 /var/www/bootstrap/cache
```

### Database Connection Errors

1. Ensure the database container is running: `docker-compose ps`
2. Check the `.env` file has correct database credentials
3. Verify database host is set to `db` (the service name in docker-compose.yml)
4. Wait a few seconds after starting containers for MySQL to fully initialize

### Container Won't Start

Check container logs:
```bash
docker-compose logs [service_name]
```

Rebuild containers:
```bash
docker-compose down
docker-compose build --no-cache
docker-compose up -d
```

### Clear Everything and Start Fresh

⚠️ **Warning:** This will delete all data including the database!

```bash
docker-compose down -v
docker-compose build --no-cache
docker-compose up -d
```

Then repeat steps 5-12 from the installation guide.

## Environment Variables

Key environment variables in `docker-compose.yml`:

- `MYSQL_DATABASE`: Database name (default: `laravel`)
- `MYSQL_ROOT_PASSWORD`: MySQL root password (default: `root`)
- `MYSQL_USER`: Database user (default: `laravel`)
- `MYSQL_PASSWORD`: Database user password (default: `secret`)

You can modify these in `docker-compose.yml` and update your `.env` file accordingly.

## Additional Resources

- [Laravel Documentation](https://laravel.com/docs)
- [Docker Documentation](https://docs.docker.com/)
- [Docker Compose Documentation](https://docs.docker.com/compose/)

## Support

If you encounter any issues, please check:
1. Docker and Docker Compose are properly installed
2. All containers are running: `docker-compose ps`
3. Container logs: `docker-compose logs`
4. File permissions are set correctly

## License

This project is open-sourced software licensed under the [MIT license](https://opensource.org/licenses/MIT).

