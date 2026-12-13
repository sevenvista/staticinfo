# Maybuy.com maintenance notice

The static page announces maintenance from 10:02 on 13 December 2026 to 04:00 on 14 December 2026, Taiwan time (UTC+8). Traditional Chinese is the default; `#en` opens the English version directly. No build step is required.

## Preview locally

Open `index.html` in a browser, or run `python3 -m http.server 8000` and visit `http://localhost:8000`.

## Deploy to GitHub Pages

1. Add these files, including `.github/workflows/pages.yml`, to your GitHub repository.
2. In the repository, open **Settings → Pages** and select **GitHub Actions** as the source.
3. Push to `main`. Every push to `main` deploys the page automatically. If the files are already on `main`, run **Deploy maintenance page** from the **Actions** tab.

The deployment uses the repository’s GitHub Pages URL. To share the English notice, append `#en` to that URL. This workflow does not change `maybuy.com` DNS.
