# Lithub — GitHub Pages

This package contains the Lithub website ready for GitHub Pages:

- `index.html` — the site (must sit at the root of the repository)
- `assets/` — the author portraits (keep this folder next to `index.html`)
- `README.md` — this file (harmless to upload; GitHub Pages serves `index.html`)

## Publish it (free)

1. Unzip this package on your computer. You will upload the **contents**
   (`index.html`, the `assets` folder, and this README) — do not upload the
   `.zip` file itself, GitHub does not unzip it.
2. On GitHub, click **New repository**. Name it e.g. `lithub`, keep it
   **Public** (free GitHub Pages needs a public repo), and create it.
3. In the empty repo, click **uploading an existing file** (or
   **Add file → Upload files**). Drag in `index.html`, the whole `assets`
   folder, and `README.md` so that `index.html` is at the repository root —
   not inside another folder. Then click **Commit changes**.
4. Go to the repo's **Settings → Pages**. Under **Build and deployment**,
   set **Source: Deploy from a branch**, branch **`main`**, folder
   **`/ (root)`**, and click **Save**.
5. Wait a minute or two, then refresh the Pages settings page. Your site
   will be live at `https://YOUR-USERNAME.github.io/lithub/`
   (with your GitHub username and repo name).

## Notes

- Portraits load lazily from `assets/`, so the page itself stays light and
  opens fast; the browser only downloads portraits as they are needed and
  caches them afterwards.
- Fonts load from Google Fonts, so visitors need an internet connection for
  the exact typography (a fallback font is used otherwise).
- A custom domain can be attached later in **Settings → Pages → Custom
  domain** without changing any files.
- To update the site later, replace `index.html` and `assets/` in the repo
  with a fresh export (same layout), and GitHub Pages redeploys automatically.
