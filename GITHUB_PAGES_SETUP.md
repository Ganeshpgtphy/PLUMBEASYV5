# Deploying PLUMBEASY V5 on GitHub Pages

The `docs/` folder contains a standalone, zero-build **GitHub Pages PWA** bundle (`index.html`, `manifest.webmanifest`, `sw.js`, `icon.svg`) using relative paths (`./`) so it works on any `https://<username>.github.io/<repo>/` URL.

## Option 1: Publish from `/docs` in an existing repository

1. Push your project to GitHub (`main` branch).
2. Open your repository on GitHub -> **Settings** -> **Pages**.
3. Under **Build and deployment**, set:
   - **Source:** `Deploy from a branch`
   - **Branch:** `main`
   - **Folder:** `/docs`
4. Click **Save**. Within 1–2 minutes, GitHub provides your live HTTPS link:
   `https://<your-github-username>.github.io/<your-repo-name>/`

## Option 2: Create a dedicated repository just for PLUMBEASY V5

1. Create a new GitHub repository (e.g., `plumbeasy-v5`).
2. Upload the 4 files inside `docs/` (`index.html`, `manifest.webmanifest`, `sw.js`, `icon.svg`) directly to the **root** of that repository.
3. Go to **Settings** -> **Pages** -> **Branch:** `main` / `/ (root)` -> **Save**.
4. Open `https://<your-github-username>.github.io/plumbeasy-v5/` on your Android phone!

## Why GitHub Pages works cleanly on Android

- GitHub Pages automatically serves over **HTTPS**, enabling Android **GPS location**, **mobile camera photo capture**, and **Add to Home Screen / PWA installation** without browser security blocks.
- Note: GitHub Pages hosts static frontend files only (no Node.js/SQLite server), so bookings and customer profile drafts are persisted in your browser's `localStorage`, and plumber profiles are clearly labelled sample demonstration data.
