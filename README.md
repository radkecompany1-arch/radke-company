# Radke Company website

A free, public website for Radke Company. No build step. Just upload it to GitHub.

## Put it online (GitHub Pages, free)

1. Create a free account at github.com.
2. Click **New repository**. Name it e.g. `radke-company`. Set it to **Public**. Create it.
3. Click **uploading an existing file**. Drag in `index.html`, `logo.png` and the `photos` folder. Click **Commit changes**.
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
2. In `index.html`, find `var GALLERY = [` and add lines like:
   `{ before:"photos/civic-before.jpg", after:"photos/civic-after.jpg", caption:"Honda Civic, premium interior" },`

## Add reviews

Only add real reviews you have permission to show. In `index.html`, find `var REVIEWS = [` and add:
`{ text:"Car looks brand new.", name:"Jane S., Springfield Lakes" },`

Paste your Google review link into `var GOOGLE_REVIEW_URL = "";` and a "Leave a Google review" button appears while there are no reviews yet.

## Prices

Prices and packages are in the page itself (search for "Packages" and "Add-ons"). If you change a price, also change it in `var CATALOG` near the bottom so the estimate matches.
