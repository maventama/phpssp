# Configuration Reference

This document provides a detailed reference for the configuration settings in the PHPSSP framework, focusing on database and rate limiter settings. Understanding these configurations is crucial for setting up and maintaining your PHPSSP application.

## Overview

The configuration settings for PHPSSP are defined in the `app/config.php` file. This file utilizes the `vlucas/phpdotenv` library to load environment variables from a `.env` file, allowing for secure and flexible configuration management.

### File Structure

- **File:** `app/config.php`
- **Purpose:** Loads configuration settings for the application, including database connection details and rate limiting parameters.

### Configuration Settings

The configuration settings are returned as an associative array, which includes the following keys:

#### 1. Database Configuration

The database configuration settings are defined under the `db` key. These settings are essential for establishing a connection to the database.

```php
'db' => [
    'host' => $_ENV['DB_HOST'],
    'name' => $_ENV['DB_NAME'],
    'user' => $_ENV['DB_USER'],
    'pass' => $_ENV['DB_PASS'],
    'port' => $_ENV['DB_PORT'],
],
```

- **`host`**: The hostname of the database server (e.g., `localhost`).
- **`name`**: The name of the database to connect to.
- **`user`**: The username used to authenticate with the database.
- **`pass`**: The password associated with the database user.
- **`port`**: The port number on which the database server is listening (default for MySQL is `3306`).

**Usage in Code:**
The `Database` class in `app/library/Database.php` uses these configuration settings to establish a connection to the database:

```php
$dsn = "mysql:host={$config['db']['host']};port={$config['db']['port']};dbname={$config['db']['name']};charset=utf8mb4";
$this->pdo = new PDO($dsn, $config['db']['user'], $config['db']['pass'], [
    PDO::ATTR_ERRMODE => PDO::ERRMODE_EXCEPTION,
    PDO::ATTR_DEFAULT_FETCH_MODE => PDO::FETCH_ASSOC,
]);
```

**Impact of Changes:**
- If any of these settings are incorrect, the application will fail to connect to the database, resulting in a `Database connection failed` error.

#### 2. Rate Limiter Configuration

The rate limiter settings are defined under the `rate_limiter` key. These settings control how many requests a user can make within a specified time window.

```php
'rate_limiter' => [
    'max_requests' => $_ENV['RATE_LIMITER_MAX_REQUESTS'],
    'time_window' => $_ENV['RATE_LIMITER_TIME_WINDOW'],
],
```

- **`max_requests`**: The maximum number of requests allowed from a single IP address within the time window.
- **`time_window`**: The time frame (in seconds) during which the requests are counted.

**Usage in Code:**
The `RateLimiter` class in `app/middleware/RateLimiter.php` uses these settings to enforce request limits:

```php
$this->maxRequests = $config['rate_limiter']['max_requests'];
$this->timeWindow = $config['rate_limiter']['time_window'];
```

**Impact of Changes:**
- Adjusting `max_requests` or `time_window` will change how the application handles traffic. Setting a very low limit may block legitimate users, while a high limit may expose the application to abuse.

### Environment Variables

The configuration settings rely on environment variables defined in the `.env` file. Here’s an example of what the `.env.example` file might look like:

```plaintext
DB_HOST=localhost
DB_NAME=nama_database
DB_USER=username
DB_PASS=password
DB_PORT=3357

RATE_LIMITER_MAX_REQUESTS=100
RATE_LIMITER_TIME_WINDOW=60
```

### Loading Environment Variables

The environment variables are loaded using the `phpdotenv` library in the `app/config.php` file:

```php
$dotenv = Dotenv\Dotenv::createImmutable(__DIR__ . '/../');
$dotenv->load();
```

This ensures that sensitive information is not hard-coded into the application and can be easily changed without modifying the codebase.

### Conclusion

Proper configuration is essential for the smooth operation of your PHPSSP application. By understanding and correctly setting the database and rate limiter configurations, you can ensure that your application is both performant and secure. Always remember to keep sensitive information secure and to test your configurations in a safe environment before deploying to production.