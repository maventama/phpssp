# How to Create Middleware in PHPSSP

This guide will walk you through the process of creating custom middleware in the PHPSSP framework. Middleware is a powerful feature that allows you to filter HTTP requests entering your application. In this guide, we will cover two examples of middleware: **Input Sanitization** and **Rate Limiting**.

## Overview of Middleware

Middleware acts as a bridge between a request and a response. It can perform various tasks such as logging, authentication, and modifying request data before it reaches the main application logic. In PHPSSP, middleware is executed in the order it is defined in the routing configuration.

## Creating Input Sanitization Middleware

### Step 1: Create the Middleware Class

1. Navigate to the `app/middleware` directory.
2. Create a new file named `InputSanitizer.php`.

```php
<?php

class InputSanitizer
{
    public function handle($method = null, $uri = null)
    {
        foreach ($_POST as $key => $value) {
            $_POST[$key] = htmlspecialchars($value, ENT_QUOTES, 'UTF-8');
        }

        foreach ($_GET as $key => $value) {
            $_GET[$key] = htmlspecialchars($value, ENT_QUOTES, 'UTF-8');
        }
    }
}
```

### Explanation

- The `InputSanitizer` class contains a `handle` method that processes incoming requests.
- It sanitizes all `$_POST` and `$_GET` data by converting special characters to HTML entities, preventing XSS (Cross-Site Scripting) attacks.

### Step 2: Register the Middleware in Routes

1. Open the `routes/web.php` file.
2. Add the `InputSanitizer` middleware to the desired routes.

```php
$router->add('GET', '/', 'HomeController@index', ['RateLimiter', 'InputSanitizer']);
$router->add('GET', '/about', 'HomeController@about', ['RateLimiter', 'InputSanitizer']);
```

### How It Works

When a request is made to the specified routes, the `InputSanitizer` middleware will execute before the controller action, ensuring that all input data is sanitized.

## Creating Rate Limiting Middleware

### Step 1: Create the Middleware Class

1. In the `app/middleware` directory, create a new file named `RateLimiter.php`.

```php
<?php

class RateLimiter
{
    private $maxRequests = 100;
    private $timeWindow = 60;

    public function __construct()
    {
        $config = require __DIR__ . '/../config.php';
        $this->maxRequests = $config['rate_limiter']['max_requests'];
        $this->timeWindow = $config['rate_limiter']['time_window'];
    }

    public function handle($method = null, $uri = null)
    {
        if (session_status() === PHP_SESSION_NONE) {
            session_start();
        }

        $ip = $this->getClientIP();
        $cacheKey = "rate_limit_{$ip}";
        $currentTime = time();

        $requests = isset($_SESSION[$cacheKey]) ? $_SESSION[$cacheKey] : [];

        $requests = array_filter($requests, function ($timestamp) use ($currentTime) {
            return $timestamp > ($currentTime - $this->timeWindow);
        });

        $requests[] = $currentTime;
        $_SESSION[$cacheKey] = $requests;

        if (count($requests) > $this->maxRequests) {
            http_response_code(429);
            echo "Too many requests. Please try again later.";
            exit;
        }
    }

    private function getClientIP()
    {
        return $_SERVER['REMOTE_ADDR'] ?? 'unknown';
    }
}
```

### Explanation

- The `RateLimiter` class controls the number of requests a user can make within a specified time window.
- It uses PHP sessions to track the number of requests made by each IP address.
- If the number of requests exceeds the limit, it responds with a `429 Too Many Requests` error.

### Step 2: Register the Middleware in Routes

1. Open the `routes/web.php` file.
2. Add the `RateLimiter` middleware to the desired routes.

```php
$router->add('GET', '/', 'HomeController@index', ['RateLimiter', 'InputSanitizer']);
$router->add('GET', '/about', 'HomeController@about', ['RateLimiter', 'InputSanitizer']);
```

### How It Works

The `RateLimiter` middleware will execute before the controller action, checking if the user has exceeded the allowed number of requests. If they have, the request is denied.

## Conclusion

By following this guide, you have learned how to create and implement custom middleware in PHPSSP for input sanitization and rate limiting. Middleware enhances the security and performance of your application by ensuring that requests are properly processed before reaching your business logic. You can create additional middleware as needed to handle other aspects of your application.