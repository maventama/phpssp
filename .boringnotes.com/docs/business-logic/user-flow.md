# User Flow: From Request to Response

This document provides a comprehensive walkthrough of a user request flow in the PHPSSP framework. It traces a request from the web route to the controller and database interaction, detailing the responsibilities of each component involved in the process.

## Overview of the Request Flow

When a user interacts with the application (e.g., by accessing a URL), the request goes through several stages before a response is generated. The flow can be summarized as follows:

1. **Incoming Request**: The request is received by the `public/index.php` file.
2. **Routing**: The request URI is parsed and matched against defined routes in `routes/web.php`.
3. **Middleware Execution**: Any middleware associated with the route is executed.
4. **Controller Action**: The corresponding controller action is invoked.
5. **Database Interaction**: If necessary, the controller interacts with the database through models.
6. **Response Generation**: The controller prepares a response, often rendering a view.
7. **Output**: The response is sent back to the user.

### Detailed Flow Breakdown

#### 1. Incoming Request

The entry point for all requests is `public/index.php`. Here, the configuration is loaded, and the request URI is parsed:

```php
$uri = parse_url($_SERVER['REQUEST_URI'], PHP_URL_PATH);
require_once __DIR__ . '/../routes/web.php';
```

This code retrieves the requested URI and includes the routing definitions from `routes/web.php`.

#### 2. Routing

In `routes/web.php`, routes are defined using the `Router` class. Each route specifies the HTTP method, URI pattern, controller action, and any middleware to apply:

```php
$router->add('GET', '/', 'HomeController@index', ['RateLimiter', 'InputSanitizer']);
```

Here, a GET request to the root URL (`/`) is mapped to the `index` method of `HomeController`, with `RateLimiter` and `InputSanitizer` as middleware.

#### 3. Middleware Execution

When a route is matched, the associated middleware is executed before the controller action. The `Router` class handles this in the `dispatch` method:

```php
foreach ($route['middleware'] as $middlewareClass) {
    $middleware = new $middlewareClass();
    $middleware->handle($method, $uri);
}
```

- **RateLimiter**: This middleware limits the number of requests a user can make in a specified time window. It checks the user's IP address and tracks request timestamps in the session. If the limit is exceeded, it sends a 429 response.
  
- **InputSanitizer**: This middleware sanitizes input data by escaping special characters in `$_POST` and `$_GET` arrays to prevent XSS attacks.

#### 4. Controller Action

After middleware execution, the router invokes the specified controller action:

```php
list($controller, $action) = explode('@', $route['action']);
require_once __DIR__ . "/../controllers/{$controller}.php";
$controllerInstance = new $controller();
return call_user_func_array([$controllerInstance, $action], $params);
```

For the root URL, this translates to:

```php
$controllerInstance = new HomeController();
return $controllerInstance->index();
```

#### 5. Database Interaction

In the `HomeController`, the `index` method prepares data for the view. If database interaction is needed, it can utilize a model:

```php
require_once __DIR__ . '/../models/UserModel.php';

class HomeController extends Controller {
    private $userModel;

    public function __construct() {
        $this->userModel = new UserModel();
    }

    public function index() {
        $users = $this->userModel->getAll(); // Fetch users from the database
        $data = ['title' => 'Home Page', 'users' => $users];
        $this->view('home', $data);
    }
}
```

The `UserModel` interacts with the database through the `Database` class, which handles the connection and query execution:

```php
public function getAll() {
    return $this->db->query("SELECT * FROM users");
}
```

#### 6. Response Generation

The controller prepares the response by rendering a view. The `view` method in the `Controller` class extracts data and includes the corresponding view file:

```php
protected function view($view, $data = []) {
    extract($data);
    require_once __DIR__ . "/../../views/{$view}.php";
}
```

In the case of the home page, it renders `views/home.php`, passing the title and user data.

#### 7. Output

Finally, the rendered HTML is sent back to the user's browser, completing the request-response cycle.

## Conclusion

This document has outlined the complete flow of a user request in the PHPSSP framework, from the initial request to the final response. Each component's role has been detailed, illustrating how they interact to fulfill user requests efficiently and securely. Understanding this flow is crucial for future developers working with PHPSSP, as it lays the foundation for extending and maintaining the application.