# Database Interaction Reference

## Overview

This document serves as a reference for interacting with the database using the `Database` class in the PHPSSP framework. The `Database` class is designed to provide a simple interface for executing SQL queries and retrieving results. This guide will cover the structure of the `Database` class, how to instantiate it, and examples of how to perform common database operations.

## Table of Contents

1. [Class Structure](#class-structure)
2. [Instantiation](#instantiation)
3. [Executing Queries](#executing-queries)
   - [Select Queries](#select-queries)
   - [Insert Queries](#insert-queries)
   - [Update Queries](#update-queries)
   - [Delete Queries](#delete-queries)
4. [Error Handling](#error-handling)
5. [Conclusion](#conclusion)

## Class Structure

The `Database` class is located in the `app/library/Database.php` file. Below is the structure of the class:

```php
class Database {
    private $pdo;

    public function __construct($config) {
        // Constructor logic
    }

    public function query($query, $params = []) {
        // Query execution logic
    }
}
```

### Properties

- **`$pdo`**: This property holds the PDO instance used to interact with the database.

### Methods

- **`__construct($config)`**: Initializes the PDO connection using the configuration provided.
- **`query($query, $params = [])`**: Executes a SQL query with optional parameters and returns the results.

## Instantiation

To use the `Database` class, you must first instantiate it. The constructor requires a configuration array that contains database connection details. This configuration is typically loaded from the `app/config.php` file.

### Example

```php
$config = require __DIR__ . '/../config.php';
$database = new Database($config);
```

The `$config` array should contain the following keys:

- **`db`**: An associative array with the following keys:
  - `host`: The database host (e.g., `localhost`).
  - `name`: The name of the database.
  - `user`: The database username.
  - `pass`: The database password.
  - `port`: The port number for the database connection.

## Executing Queries

The `Database` class provides a `query` method to execute SQL queries. This method supports parameterized queries to prevent SQL injection.

### Select Queries

To retrieve data from the database, you can use a SELECT query.

#### Example

```php
$users = $database->query("SELECT * FROM users");
```

This query retrieves all records from the `users` table. The result is an associative array of the rows returned.

### Insert Queries

To insert data into a table, you can use an INSERT query.

#### Example

```php
$database->query("INSERT INTO users (name, email) VALUES (?, ?)", ['John Doe', 'john@example.com']);
```

In this example, the `?` placeholders are replaced with the values provided in the array. This prevents SQL injection attacks.

### Update Queries

To update existing records, you can use an UPDATE query.

#### Example

```php
$database->query("UPDATE users SET email = ? WHERE name = ?", ['john.doe@example.com', 'John Doe']);
```

This query updates the email address of the user named "John Doe".

### Delete Queries

To delete records from a table, you can use a DELETE query.

#### Example

```php
$database->query("DELETE FROM users WHERE name = ?", ['John Doe']);
```

This query removes the user named "John Doe" from the `users` table.

## Error Handling

The `Database` class uses PDO's exception mode to handle errors. If a database operation fails, a `PDOException` will be thrown. It is recommended to wrap your database interactions in a try-catch block to handle these exceptions gracefully.

### Example

```php
try {
    $users = $database->query("SELECT * FROM users");
} catch (PDOException $e) {
    echo "Database error: " . $e->getMessage();
}
```

## Conclusion

The `Database` class in the PHPSSP framework provides a straightforward way to interact with a MySQL database using PDO. By following the examples provided in this reference, you can perform common database operations such as selecting, inserting, updating, and deleting records while ensuring security through parameterized queries. For more complex queries and additional functionality, consider extending the `Database` class or implementing additional methods as needed.