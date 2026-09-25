# PHP E-Commerce Website

A server-rendered online shop built with PHP. It contains storefront pages, product browsing, a shopping cart, customer registration, checkout, payment options, and a separate administration area.

## Features

- Product catalog and details
- Shopping cart and checkout
- Customer registration and account pages
- Administration area for store management
- PayPal order flow

## Tech Stack

- PHP
- MySQL
- HTML, CSS, and JavaScript

## Run Locally

1. Install XAMPP, WAMP, or another environment that provides Apache, PHP, and MySQL.
2. Start Apache and MySQL.
3. Copy or clone this repository into the server's web root, for example `C:\xampp\htdocs\project-web-ecommerce`.
4. Create a MySQL database named `ecom_store`.
5. Import the application's MySQL schema and starter data into `ecom_store`. A schema dump is not currently included in this repository, so it must be obtained or recreated before the storefront can work.
6. Update the development database connection in `includes/db.php` and `functions/functions.php` if your host, username, password, or database name differs.
7. Open `http://localhost/project-web-ecommerce/` in a browser. The administration area is under `/admin_area/`.

Use sandbox credentials when testing payments, and keep database and payment secrets outside the repository.
