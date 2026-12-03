# PHP User Authentication System

A PHP and MySQL session-based registration and login example.

## Requirements

PHP with PDO MySQL, MySQL server and a local PHP web server.

## Getting started

```bash
git clone https://github.com/MisaghMomeniB/user-auth-system-php.git
cd user-auth-system-php
# Configure includes/db.php and resolve include paths first
php -S 127.0.0.1:8000 -t public
```

## Features and usage

Create a user_auth database and a users table with id (auto-increment primary key), username and email (unique), and password (VARCHAR(255) for hashes). Registration validates required fields, email format, matching passwords and duplicate accounts. Public pages include login, registration, dashboard and logout.

## Project structure

includes/db.php — session/database bootstrap; includes/header.php and footer.php — shared layout; public/ — entry and authentication pages; css/style.css — presentation.

## Limitations and development notes

Current source requires configuration: database variables are commented out and public scripts refer to includes/ using paths that may not resolve. Adjust them to __DIR__ . '/../includes/…' before running. Use secure credentials, CSRF defenses, session ID rotation, output escaping and HTTPS before deployment.

## Contributing

Report issues with reproducible steps and submit focused pull requests describing the change and validation performed. Respect existing project licenses and attribution.
