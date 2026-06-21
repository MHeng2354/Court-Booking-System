# Court2Go

Court2Go is a PHP-based sports venue booking website that allows users to browse venues, view promotions, book courts, manage profiles, and track bookings.

## Features

- User login and registration
- Password reset via email
- Browse sports venues and venue details
- Booking and payment flow
- Favorites and profile management
- Promotions and deals page
- Support and about pages

## Tech Stack

- PHP
- MySQL / MariaDB
- HTML, CSS, JavaScript
- PHPMailer for email sending

## Project Structure

- `main.php` - homepage
- `booking_main.php` - venue listing and search
- `payment.php` - booking/payment page
- `profile.php` - user profile page
- `receipt.php` - booking receipt page
- `php/` - backend handlers for login, signup, profile updates, favorites, and password reset
- `Includes/` - shared header, footer, and navigation
- `Styles/` - CSS files
- `JavaScripts/` - front-end scripts
- `Assets/` - images and media
- `db.sql` - database schema and sample data

## Setup Instructions

1. Install a local web server such as XAMPP or WAMP.
2. Start Apache and MySQL.
3. Import the database schema from `db.sql` into MySQL.
4. Place the project in your web server root (for example, `htdocs` for XAMPP).
5. Open the project in your browser using something like:
   - `http://localhost/Assignment_WAD/`
6. If your MySQL credentials differ, update the connection settings in the PHP files accordingly.

## Database Notes

- Database name used by the project: `assignment_db`
- Default local connection settings are:
  - Host: `localhost`
  - Username: `root`
  - Password: empty

## Notes

- Some features such as password reset depend on email configuration.
- The project uses session-based authentication, so the site must be run through a local server.

## Running the App

After setup, launch the project through your local web server and open the homepage. From there, users can register, log in, browse venues, and complete bookings.
