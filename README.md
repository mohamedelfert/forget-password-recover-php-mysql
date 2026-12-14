# Forget Password Recover (PHP & MySQL)

A small plain **PHP/MySQL** login and registration demo with a **forgot-password recovery flow**: a reset link/code is emailed to the user through PHPMailer (Gmail SMTP), and the user sets a new password on the change-password page.

> This repository is a fork kept for learning/reference.

## What's included

- **Registration & login** — `index.php` (register) and `login.php`, with a `welcome.php` page after login.
- **Password recovery** — request a reset by email; the message is sent with the bundled **PHPMailer** library.
- **Change password** — `changepass.php` completes the reset.
- **Database** — MySQL schema in `login_register.sql`.
- **Credentials config** — mail/database settings live in `crediantial.php`; edit that file with your own values before running. Never commit real credentials to a public repository.

## Tech stack

| Layer | Technology |
|---|---|
| Backend | Plain PHP |
| Mail | PHPMailer (Gmail SMTP) |
| Frontend | HTML, CSS, JavaScript |
| Database | MySQL (`login_register.sql`) |

## Getting started

### Requirements

- PHP with MySQLi/PDO MySQL support
- MySQL
- A web server (Apache/XAMPP or PHP's built-in server)
- A Gmail account (or other SMTP account) for sending reset emails

### Installation

```bash
git clone https://github.com/mohamedelfert/forget-password-recover-php-mysql.git
cd forget-password-recover-php-mysql
```

1. Create a MySQL database and import `login_register.sql`.
2. Edit `crediantial.php` with your database and SMTP credentials. For Gmail, use an App Password (Google no longer supports "less secure app access").
3. Serve the project root, for example:

```bash
php -S localhost:8000
```

Then open `http://localhost:8000` to register, log in, and try the forgot-password flow.
