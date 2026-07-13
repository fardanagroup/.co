# 🌍 World Clock Website

A simple static website that displays a live digital clock for multiple time zones around the world. Built with plain HTML, CSS, and JavaScript — no dependencies required.

## Live Site

> **https://fardanagroup.github.io/website/**

The site is automatically deployed to GitHub Pages on every push to `main`.

## Features

- Real-time clocks that update every second
- 9 major cities / time zones displayed
- Shows date, time (24-hour), and UTC offset for each zone
- Responsive grid layout — works on mobile and desktop
- Pure static files — no build step, no dependencies

## Project Structure

```
website/
├── index.html                        # Main page (clock UI + JS)
├── style.css                         # Styles
├── README.md                         # This file
└── .github/
    └── workflows/
        └── deploy-pages.yml          # GitHub Actions — auto-deploy to Pages
```

## Running Locally

No build tools are needed. Simply open `index.html` in any modern browser:

```bash
# Option 1 — open directly
open index.html          # macOS
xdg-open index.html      # Linux

# Option 2 — serve with Python (avoids any file:// quirks)
python3 -m http.server 8080
# then visit http://localhost:8080
```

## Deploying to GitHub Pages

1. Go to **Settings → Pages** in your repository.
2. Under **Source**, select **GitHub Actions**.
3. Push any commit to `main` — the workflow at `.github/workflows/deploy-pages.yml` will build and publish the site automatically.
4. The live URL will be: `https://<your-username>.github.io/<repo-name>/`

## Environment Variables

This is a fully static site. **No environment variables are required.**

---

## Root Cause & Fix Summary

**Problem:** The repository was created with only an empty `README.md` and `.gitattributes`. There was no website code and no deployment configuration, so GitHub Pages had nothing to serve — the site returned a 404.

**Fix:**
- Added `index.html` — the World Clock single-page app.
- Added `style.css` — dark-themed responsive styles.
- Added `.github/workflows/deploy-pages.yml` — GitHub Actions workflow that deploys the static files to GitHub Pages on every push to `main`.
