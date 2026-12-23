# Louis Tang Website

Personal portfolio website for `louistang988-ai`, with:

- bilingual UI (EN / 中文)
- auto-loading public repositories from GitHub API
- responsive single-page layout

## Files

- `index.html` - main site
- `.nojekyll` - keeps GitHub Pages serving static files directly

## Run locally

From this folder:

```bash
python3 -m http.server 8788
```

Then open:

- `http://127.0.0.1:8788/`

## Deploy to GitHub Pages

1. Create a new repository (recommended name: `louistang988-ai.github.io`).
2. Upload all files from this folder to the repository root.
3. In repository settings, open **Pages**.
4. Set source to:
   - **Deploy from a branch**
   - Branch: `main`
   - Folder: `/ (root)`
5. Save and wait 1-3 minutes.
6. Visit your site URL shown in Pages settings.

## Notes

- Repositories section uses GitHub API:
  - `https://api.github.com/users/louistang988-ai/repos?sort=updated&per_page=12`
- If there are no public repositories yet, the page shows a fallback card.
- To change contact email, edit the `mailto:` link in `index.html`.
