# Crittr AI — GitHub Pages Site

Static marketing and legal pages for the **Crittr AI** iOS app. No build step, no npm—just HTML and CSS hosted on GitHub Pages.

## What’s in this repo

| Path | Purpose |
|------|---------|
| `index.html` | Marketing / home page |
| `support/index.html` | Support URL (FAQ + contact) |
| `privacy/index.html` | Privacy Policy URL |
| `terms/index.html` | Optional Terms of Use |
| `assets/styles.css` | Shared stylesheet |
| `assets/screenshots/` | App screenshots used on the home page |

## Deploy on GitHub Pages

1. Push this repository to GitHub (for example, `your-username/crittr-site`).
2. In the repo, go to **Settings → Pages**.
3. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
4. Choose branch `main` (or `master`) and folder **`/ (root)`**.
5. Save. After a minute or two, your site will be live at:
   - `https://<username>.github.io/<repo-name>/`

If the repository is named `crittr-site`, the base URL is:

`https://<username>.github.io/crittr-site/`

All internal links use relative paths (`./`, `../support/`, etc.) so they work under a project subdirectory.

## App Store Connect URLs

Replace `<username>` and `<repo-name>` with your GitHub username and repository name.

| Field | URL |
|-------|-----|
| **Marketing URL** | `https://<username>.github.io/<repo-name>/` |
| **Support URL** | `https://<username>.github.io/<repo-name>/support/` |
| **Privacy Policy URL** | `https://<username>.github.io/<repo-name>/privacy/` |
| **Terms** (optional) | `https://<username>.github.io/<repo-name>/terms/` |

## Before you submit to App Review

Search the HTML files for `REPLACE` comments and update:

1. **Support / contact email** — currently `kjb14d@gmail.com` in `support/index.html`, `privacy/index.html`, and `terms/index.html`.
2. **App Store link** — replace `https://apps.apple.com/app/id0000000000` in `index.html` with your real App Store URL.
3. **Effective dates** — update the dates in `privacy/index.html` and `terms/index.html` when you publish policy changes.
4. **Open Graph image** — set absolute `og:image` and `twitter:image` URLs in `index.html` after deploy (social previews require a full `https://` URL).

## Local preview

Open `index.html` in a browser, or serve the folder locally:

```bash
cd /path/to/crittr-site
python3 -m http.server 8080
```

Then visit `http://localhost:8080/`.

## License

Content © Crittr AI. Adjust as needed for your distribution.
