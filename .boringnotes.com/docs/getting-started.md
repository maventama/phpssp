# Getting Started with PHPSSP

Welcome to PHPSSP, a simple and lightweight framework for PHP. This guide will walk you through the installation process, environment setup, and running the development server.

## Table of Contents

1. [Prerequisites](#prerequisites)
2. [Installation](#installation)
3. [Environment Configuration](#environment-configuration)
4. [Running the Development Server](#running-the-development-server)
5. [Project Structure Overview](#project-structure-overview)
6. [Conclusion](#conclusion)

## Prerequisites

Before you begin, ensure you have the following installed:

- **PHP 8.0 or higher**: PHP is required to run the framework.
- **Composer**: A dependency manager for PHP, required to install PHPSSP.
- **Node.js and npm**: Required for compiling Tailwind CSS (optional, but recommended for styling).

## Installation

To install PHPSSP, you can either clone the repository or create a new project using Composer. Follow the steps below:

### Option 1: Clone the Repository

1. Open your terminal.
2. Run the following command to clone the repository:

   ```bash
   git clone https://github.com/maventama/phpssp.git
   ```

3. Navigate into the project directory:

   ```bash
   cd phpssp
   ```

4. Install the dependencies using Composer:

   ```bash
   composer install
   ```

### Option 2: Create a New Project with Composer

1. Open your terminal.
2. Run the following command to create a new project:

   ```bash
   composer create-project maventama/phpssp
   ```

3. Navigate into the project directory:

   ```bash
   cd phpssp
   ```

## Environment Configuration

PHPSSP uses environment variables for configuration. You need to set up a `.env` file based on the provided `.env.example` file.

1. Copy the `.env.example` file to create your `.env` file:

   ```bash
   cp .env.example .env
   ```

2. Open the `.env` file in a text editor and configure the database connection settings:

   ```plaintext
   DB_HOST=localhost
   DB_NAME=your_database_name
   DB_USER=your_username
   DB_PASS=your_password
   DB_PORT=3306

   RATE_LIMITER_MAX_REQUESTS=100
   RATE_LIMITER_TIME_WINDOW=60
   ```

   Replace `your_database_name`, `your_username`, and `your_password` with your actual database credentials.

## Running the Development Server

To run the development server, use PHP's built-in server. Follow these steps:

1. In your terminal, navigate to the project root directory (if you are not already there).
2. Run the following command:

   ```bash
   php -S localhost:8000 -t public
   ```

3. Open your web browser and navigate to `http://localhost:8000`. You should see the home page of your PHPSSP application.

## Project Structure Overview

Understanding the project structure will help you navigate and modify the application effectively. Here’s a brief overview of the key directories and files:

- **`app/`**: Contains the core application code.
  - **`controllers/`**: Contains the controller classes that handle requests and responses.
  - **`models/`**: Contains the model classes that interact with the database.
  - **`middleware/`**: Contains middleware classes for handling requests (e.g., input sanitization, rate limiting).
  - **`library/`**: Contains utility classes (e.g., database connection, CSRF protection).
  - **`helper.php`**: Contains helper functions used throughout the application.
  - **`config.php`**: Loads environment variables and configuration settings.

- **`public/`**: Contains publicly accessible files.
  - **`index.php`**: The entry point of the application.
  - **`css/`**: Contains compiled CSS files.

- **`routes/`**: Contains route definitions for the application.
- **`views/`**: Contains view files that render the HTML output.

## Conclusion

You have successfully set up the PHPSSP framework and run your first application. From here, you can start building your application by creating controllers, models, and views as needed. For more advanced features and customization, refer to the documentation provided in the project. Happy coding!