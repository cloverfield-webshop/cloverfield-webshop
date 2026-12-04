# Cloverfield Webshop

**Fast, complete webshop software in PHP. One-time payment. Runs on your own hosting.**

No frameworks, no monthly fees, no external services required — just PHP, MySQL/MariaDB and Apache.

[**Live demo shop**](https://designbox.nl/demo/) · [**Admin demo**](https://designbox.nl/demo/manage/) · [Screenshots](https://designbox.nl/screenshots.php?lang=en) · [Website](https://designbox.nl/index.php?lang=en) · [Buy](https://designbox.nl/shop/kopen.php?lang=en)

> The admin demo has the login details pre-filled. Feel free to try everything: the demo resets every hour and sends no e-mails.

---

## Features

- **Installation in the browser** — the installer checks your server, creates the database and your admin account
- **Products** with options, packaging units, sale prices and up to five photos each
- **Selling by the metre** — for fabric, rugs or anything cut to size
- **Categories**, subcategories and a smart search
- **Orders, payments and PDF invoices**, confirmation e-mails and shipping labels
- **Payments** via your own Mollie account (iDEAL, cards and more) — Stripe coming soon
- **VAT rules per country**, discount codes and return requests
- **Four shop languages** — English, Dutch, German and French, each with its own clean URLs
- **Your own look** — colour schemes, logo and header photo
- **SEO built in** — clean URLs, sitemap, structured data and Open Graph
- **CSV import and export** for prices, stock, orders and customers
- **One-click signed updates** from the admin
- **Security first** — prepared statements, CSRF protection, login attempt limits and a separate admin session

## Requirements

| | |
|---|---|
| PHP | 8.1 or higher (tested on 8.2) |
| Database | MySQL 8.0 or MariaDB 10.5 or higher |
| Web server | Apache with `mod_rewrite` |

## Licence and price

Cloverfield Webshop 2.0 is commercial software: **€ 89, one-time**. You get the full PHP source code, unlimited shops for yourself and your clients, and free updates within version 2.

[Buy Cloverfield Webshop](https://designbox.nl/shop/kopen.php?lang=en)

This repository does not contain the source code. It is the place to follow releases and to report bugs or suggest features.

## Questions, bugs and ideas

- Found a bug or have an idea? [Open an issue](https://github.com/cloverfield-webshop/cloverfield-webshop/issues).
- Other questions: [support](https://designbox.nl/support.php?lang=en) or shop@designbox.nl.

## About version 1

Version 1 is **no longer maintained and should not be used**: it does not meet current security standards. Version 2.0 "Evo" is a complete rewrite with security as its first priority.

## Changelog

### 2.0 — Evo (November 2026)

Complete rewrite: new admin, new storefront design, browser installer, Mollie payments (Stripe coming soon), VAT per country, signed one-click updates and a full security overhaul.
