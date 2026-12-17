# Starry Night Studio — GitHub Pages

## Run locally
1. Install Node.js 20 or newer.
2. Open this folder in a terminal.
3. Run `npm install`
4. Run `npm run dev` and open the local URL shown in the terminal.

## Publish on GitHub Pages
1. Create a GitHub repository (for example `starry-night-studio`).
2. Upload the **contents of this folder** to the repository root (so `package.json`, `src/`, `public/`, and `.github/` are at the top level).
3. Make sure the default branch is named `main`.
4. In GitHub, open **Settings → Pages** and set **Build and deployment → Source** to **GitHub Actions**.
5. Open the **Actions** tab and wait for **Deploy to GitHub Pages** to finish successfully.
6. Your site will be available at `https://YOUR-USERNAME.github.io/REPOSITORY-NAME/`.

The Vite base path is configured automatically for GitHub Actions project pages. The public site is at `/`, the admin page at `/admin/`, and the business card at `/business-card/` under your repository URL.

## Important admin limitation
This is a static GitHub Pages website. It has no private server or database. The current admin login and browser `localStorage` are **not secure authentication**: anything shipped to GitHub Pages can be inspected, and saved edits exist only in the browser/device that made them. Do not use the admin panel for private information or treat its password as secret. For secure shared editing, the site needs a backend/authentication service.
