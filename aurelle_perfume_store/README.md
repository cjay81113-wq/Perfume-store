# AURÉLLE Perfume Store

A responsive PHP perfume storefront starter project.

## Features
- Luxury-style responsive homepage
- Product detail pages
- Session-based shopping bag
- Demo checkout that stores orders in `orders.txt`
- Newsletter sign-up stored in `subscribers.txt`

## Run locally
1. Install PHP 8+ (or XAMPP).
2. Copy this folder into `htdocs` if using XAMPP.
3. Start Apache.
4. Visit `http://localhost/aurelle_perfume_store/`.

## Customize
- Product names, prices and image URLs are in `index.php` and `product.php`.
- Styling is in `assets/style.css`.
- Replace the demo checkout with a payment gateway before accepting real orders.

**Important:** This is a starter/demo store. It does not process payments. For production, add database storage, CSRF protection, input validation, HTTPS, secure admin authentication and a real payment gateway. Protect `orders.txt` and `subscribers.txt` from public access or move storage outside the web root.
