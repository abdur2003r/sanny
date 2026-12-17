Sanny Portfolio (front-end prototype)

Open index.html in a browser, or upload the whole folder to any static host.

Edit before going live:
- assets/script.js: services (SV), tools (TL), projects (PJ), blog (BL), testimonials (TS, empty = section hidden), all English/Bangla text (D).
- index.html: WhatsApp number (8801XXXXXXXXX), email, social links, CV link (id="cv").
- The contact form only validates. It does not send messages. Connect it to a form service or a WordPress handler.

Converting to WordPress: move assets/ into a theme folder, split index.html into header.php, front-page.php and footer.php, make Projects a custom post type, and use Polylang for Bangla.
