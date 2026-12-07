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

- `wp-content/uploads/`: images and logos used on the site (Unsplash photos), plus locally hosted fonts
- `database/content.sql`: pages, Elementor layouts, menus, products and settings. It has **no** user accounts, passwords, API keys, orders, logs or form entries.

WordPress core and the third-party theme and plugins listed above are not included. Install them from wordpress.org (Pro Elements from its GitHub releases).

## Restore locally

1. Install WordPress and create an admin user.
2. Install and activate the theme and plugins listed above.
3. Copy this repo's `wp-content` folder over the site's `wp-content`.
4. Import `database/content.sql` with phpMyAdmin or `mysql`.
5. Run `wp search-replace 'http://localhost/5-Landing-Page' 'http://YOUR-SITE' --all-tables`, then `wp elementor flush-css`.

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
