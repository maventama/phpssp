# How to Implement CSRF Protection in PHPSSP

Cross-Site Request Forgery (CSRF) is a type of attack that tricks the user into submitting a malicious request. To protect your application from CSRF attacks, you can implement CSRF protection using the `CSRF` class provided in the PHPSSP framework. This guide will walk you through the steps to implement CSRF protection in your forms.

## Overview of CSRF Protection

The `CSRF` class in PHPSSP provides methods to generate and verify CSRF tokens. The main functions are:

- **Generating a CSRF Token**: This token is generated when a form is created and is included as a hidden field in the form.
- **Verifying the CSRF Token**: When the form is submitted, the token is verified to ensure that the request is legitimate.

## Step-by-Step Implementation

### Step 1: Include the CSRF Class

First, ensure that the `CSRF` class is included in your helper functions or directly in your controller where you handle form submissions. The `CSRF` class is located in `app/library/CSRF.php`.

```php
require_once __DIR__ . '/../Library/CSRF.php';
```

### Step 2: Generate a CSRF Token

When rendering your form, you need to generate a CSRF token. You can do this by calling the `generateToken` method from the `CSRF` class. Here's an example of how to do this in your view file (e.g., `views/form.php`):

```php
<?php
$csrfToken = CSRF::generateToken();
?>

<form action="/submit-form" method="POST">
    <input type="hidden" name="csrf_token" value="<?= $csrfToken; ?>">
    <!-- Other form fields -->
    <button type="submit">Submit</button>
</form>
```

### Step 3: Verify the CSRF Token on Form Submission

In the controller that handles the form submission, you need to verify the CSRF token. This is typically done in the method that processes the form data. For example, in `FormController.php`:

```php
public function submit()
{
    // Verify CSRF Token
    if (!CSRF::verifyToken($_POST['csrf_token'])) {
        http_response_code(403);
        echo "Invalid CSRF token.";
        exit;
    }

    // Process the form data
    // ...
}
```

### Step 4: Handle Token Expiration and Errors

It's important to handle cases where the CSRF token is invalid or expired. You can customize the error response to provide feedback to the user. For example, you might redirect them back to the form with an error message.

### Step 5: Testing CSRF Protection

To test your CSRF protection implementation:

1. **Submit the Form**: Ensure that the form can be submitted successfully with a valid CSRF token.
2. **Modify the Token**: Try submitting the form with an invalid or missing CSRF token to see if the application correctly rejects the request.

## Conclusion

Implementing CSRF protection in your PHPSSP application is straightforward with the provided `CSRF` class. By following the steps outlined in this guide, you can secure your forms against CSRF attacks effectively. Always ensure that you verify the CSRF token on form submissions to maintain the integrity and security of your application.