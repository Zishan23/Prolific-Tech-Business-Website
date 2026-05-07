<div align="center">

# Prolific Tech

**Company website** — marketing site, careers, and contact flows with a classic HTML/CSS/JS front end and PHP mail handlers.

[![PHP](https://img.shields.io/badge/PHP-777BB4?style=for-the-badge&logo=php&logoColor=white)](https://www.php.net/)
[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![Bootstrap](https://img.shields.io/badge/Bootstrap-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white)](https://getbootstrap.com/)

</div>

---

## At a glance

| | |
| :--- | :--- |
| **Purpose** | Public-facing site: services, portfolio highlights, team, FAQ, contact, careers |
| **Rendering** | Multi-page **static HTML** with **PHP** endpoints for email |
| **Styling** | Custom CSS + **Bootstrap 4** + **Font Awesome** / **Ionicons** |
| **Interactivity** | **jQuery** + carousels, lightbox, counters, smooth UX helpers |

---

## Highlights

- **Responsive layout** — desktop and mobile-friendly sections and navigation  
- **SEO-ready** — meta tags, `sitemap.xml`, `robots.txt`, structured data (FAQ)  
- **Contact** — form integration plus optional **PHPMailer** flows in PHP  
- **Careers** — dedicated **careers** page (HTML + PHP where applications are processed)  
- **Rich UI libs** — Owl Carousel, Lightbox, Waypoints, and bundled vendor assets under `lib/`

---

## Tech stack

| Layer | Technologies |
| :--- | :--- |
| **Markup & content** | HTML5 |
| **Presentation** | CSS3, Bootstrap 4.6, custom `css/style.css` |
| **Client scripts** | JavaScript, jQuery 3.6, `js/main.js` |
| **Server** | PHP (built-in server fine for local dev) |
| **Mail** | [PHPMailer](https://github.com/PHPMailer/PHPMailer) via Composer |
| **Dependencies** | Composer (`composer.json` / `composer.lock`) |

Third-party services referenced in the templates include **FormSubmit**, **Google Maps** embeds, and **Google AdSense** (see `index.html`).

---

## Quick start

**Requirements:** PHP 8+ recommended, and [Composer](https://getcomposer.org/) if you reinstall dependencies.

```bash
git clone https://github.com/Zishan23/Prolific-Tech-Business-Website.git
cd Prolific-Tech-Business-Website

# Optional: refresh vendor if you change composer.json
# composer install

# For PHPMailer (contact / careers), set an app password locally — do not commit it
# export GMAIL_APP_PASSWORD="your-gmail-app-password"

php -S localhost:8080
```

Open **http://localhost:8080** — the homepage is `index.html`.  
PHP routes such as `contactme.php` and `careers.php` need a **PHP-capable host** in production (not plain static hosting alone).

---

## Project layout

```
CalabrixTech-Company/
├── css/                 # Main stylesheet(s)
├── images/              # Logos, photos, icons
├── js/                  # Application scripts (e.g. main.js)
├── lib/                 # Frontend vendors (jQuery plugins, carousel, lightbox, …)
├── tmp-uploads/         # Upload scratch space (if used by PHP flows)
├── vendor/              # Composer packages (PHPMailer, autoload)
├── index.html           # Landing page
├── careers.html         # Careers (static shell)
├── careers.php          # Careers / applications (server-side)
├── contactme.php        # Contact mail handler
├── composer.json
├── composer.lock
├── sitemap.xml
├── robots.txt
└── README.md
```

---

## Configuration notes

- **SMTP / Gmail:** `contactme.php` and `careers.php` read **`GMAIL_APP_PASSWORD`** from the environment. Create a [Google app password](https://support.google.com/accounts/answer/185833) and export it before running PHP locally or configure it on your host. Update `Username` / `setFrom` / `addAddress` in those files for your inbox. Never commit passwords.  
- **Canonical URLs:** Replace placeholder domains in HTML, `sitemap.xml`, and `robots.txt` with your production URL.  
- **Forms:** The contact section may use **FormSubmit**; align `action` and hidden fields with your inbox or backend.

---

## License

Add a `LICENSE` file if you plan to open-source or distribute this repository.
