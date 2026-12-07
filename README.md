# UX Shikho: Landing Page (WordPress)

Lab project 5 of 9 · **Live:** https://uxshikho.masumaflow.com

Designed to drive sign-ups, "UX Shikho" is a single-page landing website for a 12-week UI/UX design bootcamp, built with WordPress, the Hello Elementor theme and Pro Elements on a local server. The page tells a clear story, moving from a bold hero with a prominent "Apply" button through how the course works, the curriculum, student work, the mentor, pricing, testimonials and FAQ, ending with an enrolment form. Calls to action are placed at key points throughout, supported by a countdown timer, an early-bird discount popup, a highlighted "Best value" pricing card and a sticky mobile button. The project demonstrates the importance of content hierarchy, visual design and CTA placement in turning visitors into customers.

## Built with

WordPress 7.1.5, on a local XAMPP server, now hosted at https://uxshikho.masumaflow.com

**Theme**

- Hello Elementor 3.5.2

**Plugins**

- All-in-One WP Migration and Backup 7.114
- Elementor 4.4.2
- PRO Elements 4.4.2

## What is in this repo

The **complete WordPress site**: WordPress core, the theme, every plugin, all uploaded images and locally hosted fonts, plus `database/full-site.sql`.

For privacy, the database export has **no** admin password hash, login sessions, security keys, chatbot log, payment settings, orders or form submissions. `wp-config.php` is not included either (it holds database settings and secret keys); use the `wp-config-sample.php` that comes with WordPress.

## Run it locally (XAMPP)

1. Clone this repo into `C:\xampp\htdocs\5-Landing-Page`.
2. Create a MySQL database in phpMyAdmin and import `database/full-site.sql`.
3. Copy `wp-config-sample.php` to `wp-config.php` and fill in the database name, user and password. Add fresh keys from https://api.wordpress.org/secret-key/1.1/salt/
4. If you use a different folder or domain, run `wp search-replace 'http://localhost/5-Landing-Page' 'http://YOUR-SITE' --all-tables`.
5. Set an admin password: `wp user update admin --user_pass=NEW-PASSWORD`.
6. Go to Settings > Permalinks and click Save, then open the site.

## Screenshots

**Hero with main call to action**

![Hero with main call to action](screenshots/5-hero.jpg)

**Curriculum**

![Curriculum](screenshots/r5-mid.jpg)

**Countdown & pricing**

![Countdown & pricing](screenshots/r5-cta.jpg)

**FAQ & enrol form**

![FAQ & enrol form](screenshots/r5-end.jpg)

---

Made by **Masuma Shikder** for the Web Engineering Lab (0613-228), Department of Multimedia and Creative Technology, Daffodil International University, Summer 2026.
