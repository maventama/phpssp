# How to Define Routes in PHPSSP

This guide provides detailed instructions on how to define routes in the PHPSSP framework. It covers the syntax for defining both GET and POST routes, the use of middleware, and examples to illustrate the concepts.

## Overview of Routing in PHPSSP

Routing in PHPSSP is managed by the `Router` class, which is responsible for mapping incoming requests to their corresponding controller actions. The routing configuration is typically defined in the `routes/web.php` file.

### Key Components

- **Router Class**: This class handles the registration and dispatching of routes.
- **Middleware**: Functions that can be executed before or after the route handler, allowing for operations like input sanitization and rate limiting.

## Defining Routes

To define a route, you will use the `add` method of the `Router` class. The method signature is as follows:

```php
public function add($method, $route, $action, $middleware = [], $name = null)
```

### Parameters

- **$method**: The HTTP method (e.g., `GET`, `POST`).
- **$route**: The URL pattern for the route.
- **$action**: The controller action to invoke when the route is matched.
- **$middleware**: An array of middleware classes to apply to the route.
- **$name**: An optional name for the route, which can be used for generating URLs.

### Example of Defining GET Routes

In the `routes/web.php` file, you can define routes as follows:

```php
$router->add('GET', '/', 'HomeController@index', ['RateLimiter', 'InputSanitizer']);
$router->add('GET', '/about', 'HomeController@about', ['RateLimiter', 'InputSanitizer']);
```

In this example:
- The root URL (`/`) is mapped to the `index` method of the `HomeController`.
- The `/about` URL is mapped to the `about` method of the same controller.
- Both routes utilize the `RateLimiter` and `InputSanitizer` middleware.

### Example of Defining POST Routes

You can also define POST routes similarly:

```php
$router->add('POST', '/submit-form', 'FormController@submit', ['RateLimiter', 'InputSanitizer']);
```

This route:
- Maps the `/submit-form` URL to the `submit` method of the `FormController`.
- Applies the same middleware for rate limiting and input sanitization.

### Dynamic Routes

PHPSSP supports dynamic routing, allowing you to capture parameters from the URL. For example:

```php
$router->add('GET', '/test/{var}', 'HomeController@test', ['RateLimiter', 'InputSanitizer'], 'test.route');
$router->add('GET', '/test/{var}/{detail}', 'HomeController@detail', ['RateLimiter', 'InputSanitizer']);
```

In these routes:
- `{var}` and `{detail}` are placeholders that will match any value in that segment of the URL.
- The matched values can be accessed in the controller methods.

## Middleware Usage

Middleware can be applied to routes to perform actions such as input validation, authentication, or logging. In the examples above, both `RateLimiter` and `InputSanitizer` middleware are used.

### Rate Limiter Middleware

The `RateLimiter` class limits the number of requests from a single IP address within a specified time window. If the limit is exceeded, it returns a `429 Too Many Requests` response.

### Input Sanitizer Middleware

The `InputSanitizer` class sanitizes input data from `$_POST` and `$_GET` to prevent XSS attacks. It uses `htmlspecialchars` to encode special characters.

## Dispatching Routes

Once the routes are defined, the `dispatch` method is called to handle incoming requests:

```php
$router->dispatch($_SERVER['REQUEST_METHOD'], parse_url($_SERVER['REQUEST_URI'], PHP_URL_PATH));
```

This line retrieves the HTTP method and the requested URI, then processes the request through the defined routes.

## Conclusion

Defining routes in PHPSSP is straightforward and flexible, allowing for both static and dynamic routing. By utilizing middleware, you can enhance the security and functionality of your application. For further customization, refer to the `Router` class and explore additional middleware options.

### Additional Resources

- [PHPSSP GitHub Repository](https://github.com/maventama/phpssp)
- [PHP Documentation](https://www.php.net/manual/en/index.php)

By following this guide, you should be able to effectively define and manage routes in your PHPSSP application.