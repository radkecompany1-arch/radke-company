# Radke Company website

A free, public website for Radke Company. No build step. Just upload it to GitHub.

## Put it online (GitHub Pages, free)

1. Create a free account at github.com.
2. Click **New repository**. Name it e.g. `radke-company`. Set it to **Public**. Create it.
3. Click **uploading an existing file**. Drag in all the files and folders. Click **Commit changes**.
4. Go to **Settings > Pages**. Under "Build and deployment", set Source to **Deploy from a branch**, Branch **main**, folder **/ (root)**. Save.
5. After about a minute your site is live at `https://YOUR-USERNAME.github.io/radke-company/`.

Want your own address (e.g. radkecompany.com.au)? Buy the domain, then add it under Settings > Pages > Custom domain.

## Get quote requests by email (Formspree, free)

1. Sign up at formspree.io and create a new form. Copy the URL it gives you (looks like `https://formspree.io/f/abcdwxyz`).
2. Open `index.html`, find `var FORM_ENDPOINT = "";` and paste the URL between the quotes.
3. Upload the edited file to GitHub (open the file in your repo, click the pencil, paste, commit).

Already done: the form is wired to your Formspree form. If you ever remove the URL, it falls back to a pre-filled text message.

## Add your photos

1. Upload the photos into the `photos` folder on GitHub.
2. In `index.html`, search for "before and after pairs". Copy a whole `<figure>` block, then change the file names, descriptions (`alt`) and caption.

## Add reviews

Only add real reviews you have permission to show. In `index.html`, search for "real reviews" and follow the note there. The Google review link is on the "Leave a Google review" button.

## Other pages

- `terms.html`: terms of service.
- `refunds.html`: cancellation and refund policy. The cancellation rule is also in `index.html` and `llms.txt`.
- `privacy.html`: what happens to customer details. Update it if you change form service or add tracking.
- `404.html`: shown when a page doesn't exist.
- `sitemap.xml`: helps Google find the pages. Submit it in Google Search Console.

## Link preview and AI summary

- `og-image.jpg` is the picture shown when the site link is shared. If the site moves to a new address, update the full web addresses near the top of `index.html`.
- `llms.txt` is a plain summary for AI assistants. It isn't shown on the page, but anyone can open it. Update it when prices or services change.

## Prices

Prices and packages are in the page itself (search for "Packages" and "Add-ons"). If you change a price, also change it in `var CATALOG` near the bottom so the estimate matches, and in `llms.txt`.
