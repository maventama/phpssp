# Form Submission Flow

## Overview

This document outlines the form submission process in the PHPSSP framework, detailing how input is handled, validated, and how responses are generated. The flow involves several components, including middleware for input sanitization and rate limiting, a controller for processing the request, and a model for interacting with the database.

## Directory Structure

The relevant files for the form submission process are located in the following directories:

- **app/middleware/**: Contains middleware for input sanitization and rate limiting.
- **app/controllers/**: Contains controllers that handle the business logic.
- **app/models/**: Contains models that interact with the database.
- **routes/**: Contains route definitions that map URLs to controller actions.
- **public/**: Contains the entry point for the application.

## Flow of Form Submission

When a user submits a form, the request flows through several components in the PHPSSP framework. Below is a detailed breakdown of this flow:

1. **User Submits Form**
   - The form is submitted via a POST request to the `/submit-form` endpoint.

2. **Routing**
   - The request is routed through `routes/web.php`, where the route for the form submission is defined:
     ```php
     $router->add('POST', '/submit-form', 'FormController@submit', ['RateLimiter', 'InputSanitizer']);
     ```
   - This line indicates that the `submit` method of `FormController` will handle the request, and it will pass through the `RateLimiter` and `InputSanitizer` middleware.

3. **Middleware Execution**
   - **Rate Limiter** (`app/middleware/RateLimiter.php`):
     - The `RateLimiter` middleware checks how many requests have been made by the client IP within a specified time window. If the limit is exceeded, it responds with a 429 status code and an error message.
     - The rate limit configuration is loaded from `app/config.php`, which retrieves values from environment variables.
   - **Input Sanitizer** (`app/middleware/InputSanitizer.php`):
     - The `InputSanitizer` middleware sanitizes the input data by converting special characters to HTML entities, preventing XSS (Cross-Site Scripting) attacks. It processes both `$_POST` and `$_GET` data:
     ```php
     foreach ($_POST as $key => $value) {
         $_POST[$key] = htmlspecialchars($value, ENT_QUOTES, 'UTF-8');
     }
     ```

4. **Controller Handling**
   - After passing through the middleware, the request is dispatched to the `submit` method in `FormController` (assumed to be defined in `app/controllers/FormController.php`):
     ```php
     public function submit()
     {
         // Handle form submission logic
     }
     ```
   - The controller retrieves the sanitized input from `$_POST`, processes it (e.g., validation, business logic), and prepares a response.

5. **Model Interaction**
   - If the form submission involves saving data to the database, the controller will interact with a model (e.g., `UserModel`) to perform database operations. The model is instantiated in the controller:
     ```php
     require_once __DIR__ . '/../models/UserModel.php';
     $userModel = new UserModel();
     $userModel->save($data); // Example method to save data
     ```

6. **Response Generation**
   - After processing the form submission, the controller generates a response. This could involve redirecting the user to a different page or returning a success message.
   - The response is sent back to the client, completing the request cycle.

## Summary

The form submission process in PHPSSP is designed to be secure and efficient, utilizing middleware for input sanitization and rate limiting, while the controller and model handle the business logic and data persistence. This structured approach ensures that user input is properly managed and that the application remains responsive and secure against common web vulnerabilities.