# Architecture Overview

## Introduction

This document provides a comprehensive overview of the architecture of the PHPSSP framework. PHPSSP is designed to be a lightweight and easy-to-use framework for PHP applications. The architecture is organized into several key components, each with specific responsibilities that facilitate a clean separation of concerns and enhance maintainability.

## Folder Structure

The project follows a structured folder hierarchy, which is outlined below:

```
/phpssp
│
├── app
│   ├── controllers
│   ├── middleware
│   ├── library
│   ├── models
│   ├── views
│   └── helper.php
│
├── public
│   ├── css
│   └── index.php
│
├── routes
│   └── web.php
│
├── .env.example
├── composer.json
├── composer.lock
├── LICENSE
└── readme.md
```

### Key Directories and Files

- **app/**: The core application logic resides here, including controllers, middleware, libraries, models, and views.
- **public/**: This directory contains publicly accessible files, including the entry point of the application (`index.php`) and compiled CSS files.
- **routes/**: This directory defines the application's routing logic.
- **.env.example**: An example environment configuration file for database and rate limiter settings.
- **composer.json**: The file that defines the project dependencies and autoloading configuration.

## Component Responsibilities

### 1. Controllers

Located in `app/controllers`, controllers handle incoming requests and return responses. They orchestrate the flow of data between models and views. For example, `HomeController.php` contains methods like `index()` and `about()`, which prepare data for rendering the home and about pages, respectively.

#### Example: HomeController

```php
class HomeController extends Controller {
    public function index() {
        $data = ['title' => 'Home Page', 'message' => 'Ini adalah halaman home.'];
        $this->view('home', $data);
    }
}
```

### 2. Middleware

Middleware components, found in `app/middleware`, are used to filter requests before they reach the controllers. They can perform tasks such as input sanitization and rate limiting.

#### Example: RateLimiter

The `RateLimiter.php` middleware checks the number of requests from a user within a specified time window. If the limit is exceeded, it returns a 429 status code.

```php
public function handle($method = null, $uri = null) {
    // Logic to limit requests
}
```

### 3. Libraries

The `app/library` directory contains reusable components that provide specific functionalities, such as database connections and CSRF protection.

#### Example: Database

The `Database.php` library manages the database connection using PDO, allowing for secure and efficient database interactions.

```php
class Database {
    public function __construct($config) {
        // Create PDO instance
    }
}
```

### 4. Models

Models, located in `app/models`, represent the data structure and business logic of the application. They interact with the database and encapsulate data retrieval and manipulation logic.

#### Example: UserModel

The `UserModel.php` retrieves user data from the database.

```php
class UserModel extends Model {
    public function getAll() {
        return $this->db->query("SELECT * FROM users");
    }
}
```

### 5. Views

Views, located in `app/views`, are responsible for rendering the user interface. They receive data from controllers and display it to the user.

#### Example: home.php

The `home.php` view displays the title and message passed from the `HomeController`.

```php
<h1><?= e($title); ?></h1>
<p><?= e($message); ?></p>
```

### 6. Routing

Routing is defined in `routes/web.php`, where the application maps URLs to specific controller actions. The `Router` class handles the dispatching of requests to the appropriate controller based on the request method and URI.

#### Example: Route Definition

```php
$router->add('GET', '/', 'HomeController@index', ['RateLimiter', 'InputSanitizer']);
```

This line maps the root URL (`/`) to the `index` method of `HomeController`, applying the `RateLimiter` and `InputSanitizer` middleware.

## Interaction Flow

When a user accesses the application, the following flow occurs:

1. **Request Handling**: The request is routed through `public/index.php`, which initializes the application and includes the routing logic from `routes/web.php`.
   
2. **Middleware Execution**: The defined middleware (e.g., `RateLimiter`, `InputSanitizer`) is executed before the request reaches the controller.

3. **Controller Action**: The appropriate controller method is invoked based on the route definition. The controller prepares data and calls the view.

4. **View Rendering**: The view is rendered with the provided data and returned as the HTTP response.

## Conclusion

The architecture of PHPSSP is designed to be modular and maintainable, allowing developers to easily extend and customize the framework. Each component has a clear responsibility, promoting a clean separation of concerns that enhances the overall structure of the application. This architecture not only simplifies development but also improves the scalability and maintainability of PHP applications.