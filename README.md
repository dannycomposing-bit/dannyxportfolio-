# Danial Ekteshafy — Composer Portfolio

Static portfolio site with embedded audio players and a showreel section.

## Local preview

Open `index.html` in a browser, or run a simple server:

```powershell
cd C:\Users\ELECTRICWIZARD\danial-ekteshafy-portfolio
python -m http.server 8080
```

Then visit `http://localhost:8080` (recommended — audio works more reliably than `file://`).

## Add your reel video

Copy your montage file to:

`media/Trip1.mp4` (referenced in `index.html` as the montage reel)

Use **MP4 (H.264 + AAC)** for broad browser support. Keep it under ~50 MB if possible for faster loading on GitHub Pages.

## Publish on GitHub Pages

1. Create a new public repo on GitHub (e.g. `danial-ekteshafy-portfolio`).
2. Push this folder to the `main` branch.
3. In the repo: **Settings → Pages → Build and deployment → Source: GitHub Actions** or **Deploy from branch** → `main` / `/ (root)`.
4. Your site will be at `https://<username>.github.io/<repo>/`.

**Note:** `audio/sirens-no-1.wav` is large (~81 MB). GitHub allows files under 100 MB, but visitors may wait on first play. Consider exporting an MP3 version later to shrink the repo.

## Contact

dannycomposing@gmail.com