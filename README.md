# Bloomendstich — XAMPP PHP + MySQL Website

## XAMPP installation and asset-path fix

1. Open `C:\xampp\htdocs\` in File Explorer.
2. Back up or rename the older Bloomendstich folder before replacing it.
3. Extract this ZIP. The main `index.php` must be inside the project folder.
4. Start **Apache** and **MySQL** in XAMPP.
5. Open the storefront using the actual folder path, for example:
   `http://localhost/bloomendstich/`
6. Open admin using the same folder path:
   `http://localhost/bloomendstich/admin/login.php`

**Important:** The application now detects its full location relative to Apache's document root. It can load its CSS and product images even when extracted one folder deeper than expected. The URL in your browser must still match the real folders under `htdocs`. For example, if the file is at `htdocs\shop\bloomendstich\index.php`, use `http://localhost/shop/bloomendstich/`.

## Database setup

1. Open `http://localhost/phpmyadmin/`.
2. Use **Import** and select `C:\xampp\htdocs\bloomendstich\database.sql`.
3. The SQL file creates the `bloomendstich_db` database, tables, admin account and starter products.
4. The default local XAMPP MySQL settings are in `config/config.php`:
   - Host: `127.0.0.1`
   - Database: `bloomendstich_db`
   - Username: `root`
   - Password: empty
5. If your MySQL root password is not empty, update `DB_PASS` in `config/config.php`.

## Default admin login

- Email: `admin@bloomendstich.com`
- Password: `Bloom@12345`

Change the password after the first login.

## Quick troubleshooting

- If the homepage says **Not Found**, make sure the browser URL follows the real folder path under `htdocs`.
- If the page opens but looks plain or product photos are broken, replace the older project files with this package. The updated `config/config.php` detects nested folder paths for CSS and image URLs.
- If you use Apache on port 8080, add `:8080` to the URL.
- A database connection error is separate from a 404 or missing CSS/images. Check the database name and credentials in `config/config.php` if it appears.

## Features

- PHP 8+, MySQL, PDO, HTML, CSS, JavaScript and Bootstrap 5.
- Responsive colourful premium handmade boutique storefront.
- Starter products with provided photographs.
- Medium and Large size prices in PKR, editable in admin.
- Search, category filters, cart and checkout.
- Orders stored in MySQL, stock updates and WhatsApp order summary.
- Admin dashboard, product management, image uploads, order management and password change.

## Notes

Starter prices are editable sample prices. Cash on Delivery, Easypaisa and JazzCash are checkout selections only; no online payment gateway is connected. WhatsApp opens a prepared order message and the customer must press Send.
