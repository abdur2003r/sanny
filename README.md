# Sanny Portfolio

Static portfolio website (HTML, CSS, JavaScript). No build step needed.

## Deploy: GitHub + Vercel

1. Create a new repository on GitHub (for example `sanny-portfolio`).
2. Upload these files to the repository root (index.html must be at the top level, not inside a sub-folder).
3. Go to vercel.com, log in with GitHub, click **Add New > Project**, and import the repository.
4. Framework Preset: **Other**. Leave Build Command and Output Directory empty. Click **Deploy**.
5. Every future `git push` redeploys the site automatically.

## Edit before going live

- `assets/script.js`: services, tools, projects, blog posts, testimonials (empty list = section hidden), English and Bangla text.
- `index.html`: WhatsApp number (`8801XXXXXXXXX`), email, social links, CV link (`id="cv"`), page title and meta description.
- Put your CV file in the repo (for example `assets/cv.pdf`) and set the CV link `href` to `assets/cv.pdf`.

## Contact form

The form only validates input. It does not send messages yet. Connect it to a form service (such as Formspree or Web3Forms) or a Vercel serverless function before going live.
