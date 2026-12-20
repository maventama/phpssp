# Middleware Architecture in PHPSSP

## Overview

Middleware in PHPSSP serves as a mechanism to filter HTTP requests entering the application. It allows developers to execute code before or after a request is processed, enabling functionalities such as input sanitization, rate limiting, authentication, and more. This document provides a comprehensive overview of the middleware architecture in PHPSSP, detailing how middleware is applied to routes and the flow of requests through the middleware stack.

## Middleware Components

### 1. Input Sanitizer

**File:** `app/middleware/InputSanitizer.php`

The `InputSanitizer` class is responsible for sanitizing user input from both `$_POST` and `$_GET` superglobals. It uses the `htmlspecialchars` function to convert special characters to HTML entities, preventing XSS (Cross-Site Scripting) attacks.

**Key Functionality:**
- **Sanitization Process:**
  - Loops through `$_POST` and `$_GET` arrays.
  - Applies `htmlspecialchars` to each value, ensuring that any special characters are encoded.

**Usage in Middleware:**
- Applied to routes that handle user input, ensuring that all incoming data is sanitized before further processing.

### 2. Rate Limiter

**File:** `app/middleware/RateLimiter.php`

The `RateLimiter` class controls the number of requests a user can make to the application within a specified time frame. This helps prevent abuse and ensures fair usage of resources.

**Key Functionality:**
- **Configuration:**
  - Reads configuration values for `max_requests` and `time_window` from `config.php`.
- **Request Tracking:**
  - Uses PHP sessions to track the timestamps of requests made by the user's IP address.
  - Filters out timestamps that fall outside the defined time window.
- **Rate Limiting Logic:**
  - If the number of requests exceeds the allowed limit, it responds with a `429 Too Many Requests` status code and an appropriate message.

**Usage in Middleware:**
- Applied to routes that are sensitive to excessive requests, such as forms or APIs.

## Middleware Application in Routes

Middleware is applied to routes defined in the `routes/web.php` file. Each route can specify one or more middleware classes to be executed in the order they are listed.

### Example Route Definitions

```php
$router->add('GET', '/', 'HomeController@index', ['RateLimiter', 'InputSanitizer']);
$router->add('GET', '/about', 'HomeController@about', ['RateLimiter', 'InputSanitizer']);
```

In the above examples:
- The `RateLimiter` and `InputSanitizer` middleware are applied to the root (`/`) and about (`/about`) routes.
- When a request is made to either of these routes, the following flow occurs:
  1. **Rate Limiting:**
     - The `RateLimiter` checks if the request exceeds the allowed limit.
     - If the limit is exceeded, the request is halted, and a response is sent back.
  2. **Input Sanitization:**
     - The `InputSanitizer` sanitizes any input data from the request.

### Middleware Execution Flow

When a request is dispatched, the `Router` class handles the following steps:

1. **Route Matching:**
   - The router matches the incoming request method and URI against the defined routes.
2. **Middleware Handling:**
   - For each middleware associated with the matched route, an instance of the middleware class is created, and its `handle` method is invoked.
   - Middleware execution is sequential; each middleware must complete before the next one is executed.
3. **Controller Action Execution:**
   - After all middleware have been processed, the corresponding controller action is called, passing any parameters extracted from the route.

### Example of Middleware Execution

For a request to the root route (`/`):
- The request flows through:
  - **`routes/web.php`**: Defines the route and associates it with `RateLimiter` and `InputSanitizer`.
  - **`Router.php`**: Matches the route and dispatches the request.
  - **`RateLimiter.php`**: Checks the request limit.
  - **`InputSanitizer.php`**: Sanitizes input data.
  - **`HomeController.php`**: Executes the `index` method to render the home page.

## Conclusion

The middleware architecture in PHPSSP provides a powerful and flexible way to manage request processing. By allowing developers to define middleware for specific routes, PHPSSP enhances security and performance while maintaining a clean separation of concerns. Understanding how middleware works and how to apply it effectively is crucial for building robust applications with PHPSSP.