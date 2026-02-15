# Submarina#2 — Website

Static single-page site for **Submarina#2**, a family-owned sub shop in Tierrasanta, San Diego (since 1979). Built so customers can find the menu and call to order instead of relying on Facebook.

## What’s included

- **One page:** Hero, full menu (Deli, Subs, Extras, Catering, Styles, Our Faves), hours, address, contact.
- **Tap-to-call:** Phone number (858) 560-5420 in header, hero, contact, footer, and a sticky bar on mobile.
- **Brand styling:** Maroon, yellow-orange, black, and cream to match the in-store menu boards.
- No build step: plain HTML and CSS only.

## How to edit

1. **Menu, hours, address, phone**  
   Open `index.html` and edit the text. Menu content is in the `<section id="menu">` area; hours and address are in `<section id="hours">` and the footer. Search for `858-560-5420` to update the phone number everywhere.

2. **Colors or layout**  
   Edit `styles.css`. Brand colors are at the top in `:root` (e.g. `--maroon`, `--yellow-orange`, `--cream`).

3. **Title and meta**  
   In `index.html`, change the `<title>` and `<meta name="description">` in the `<head>`.

## Run locally

Open `index.html` in a browser, or use a simple server:

```bash
# Python 3
python3 -m http.server 8000

# Node (npx)
npx serve .
```

Then visit `http://localhost:8000` (or the port shown).

## Deploy

The site is static. Deploy the contents of this folder to any static host.

### Cloudflare Pages (with GitHub) — recommended for a dev/preview URL

1. **Push this folder to GitHub** (if not already):
   ```bash
   cd /path/to/submarina2-website
   git init
   git add .
   git commit -m "Initial commit"
   # Create a new repo on github.com (e.g. your-username/submarina2-website), then:
   git remote add origin https://github.com/YOUR_USERNAME/submarina2-website.git
   git branch -M main
   git push -u origin main
   ```

2. **Connect to Cloudflare Pages:**
   - Go to [Cloudflare Dashboard](https://dash.cloudflare.com) → **Workers & Pages** → **Create** → **Pages** → **Connect to Git**.
   - Choose **GitHub** and authorize; select the `submarina2-website` repo.
   - **Build settings:**
     - **Framework preset:** None
     - **Build command:** (leave empty)
     - **Build output directory:** `/` (root)
   - Click **Save and Deploy**.

3. **Your site** will be live at a URL like `https://submarina2-website.pages.dev` (or a custom subdomain you set). Every push to `main` will trigger a new deploy.

No build step or environment variables required for Cloudflare.

### Other hosts

- **Netlify:** Drag the folder into [Netlify Drop](https://app.netlify.com/drop), or connect a Git repo and set publish directory to the project root.
- **Vercel:** Run `npx vercel` in the project folder or connect the repo; no build command needed.
- **GitHub Pages:** Push the repo and enable Pages in repo Settings → Pages; choose “Deploy from a branch” and pick the branch and `/ (root)`.
- **Other hosts:** Upload `index.html`, `styles.css`, and any assets. Set the document root to this folder so `index.html` is the default.

No build step or environment variables required.

## Files

| File         | Purpose                          |
| ------------ | --------------------------------- |
| `index.html` | Page structure and all content   |
| `styles.css` | Layout and brand styling         |
| `README.md`  | This file                        |

## Business details (confirm before launch)

- **Phone:** (858) 560-5420  
- **Address:** 10645 Tierrasanta Blvd, San Diego, CA 92124  
- **Hours:** Mon–Fri 10:00am–7:00pm, Sat 10:15am–5:00pm, Sun 11:00am–3:00pm  

Call the store once to confirm hours and address are current.
