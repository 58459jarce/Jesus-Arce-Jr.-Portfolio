# Jesus Arce Jr. — Portfolio (Static Site)

This repo contains a static portfolio site (HTML/CSS only). It’s **GitHub Pages–ready**: no build step, just push and publish.

## Files
- `index.html`, `projects.html`, `about.html`, `contact.html`, `collaborate.html`
- `/projects/` — PDFs (case studies)
- Inline CSS & images (embedded as data URIs). No external dependencies.

## Quick Deploy (GitHub Pages)

**Option A — Drag & Drop (easiest)**
1. Create a new GitHub repo (e.g., `jesus-arce-portfolio`).
2. Click **Add file → Upload files** and upload **all files/folders from this zip** (don’t upload the zip itself).
3. Commit to the **main** branch.
4. Go to **Settings → Pages**.
   - **Source**: “Deploy from a branch”
   - **Branch**: `main` / **root** (`/`)
5. Save — it will publish to `https://<your-username>.github.io/<repo-name>/`

**Option B — Git (terminal)**
```bash
# 1) Unzip locally, cd into the folder that contains index.html
git init
git branch -M main
git add .
git commit -m "Initial commit — portfolio"
# 2) Create an empty repo on GitHub, then:
git remote add origin https://github.com/<your-username>/<repo-name>.git
git push -u origin main
# 3) Enable Pages:
#    Settings → Pages → Source: Deploy from a branch → main / (root)
```

### Custom Domain (optional)
- In **Settings → Pages**, set your domain (e.g., `jesusarcejr.com`) and add the DNS `CNAME` record at your registrar.
- GitHub will create a `CNAME` file automatically after you save the custom domain.

### Notes
- If you change file/folder names, make sure the links in the HTML still point to the right paths.
- You can edit copy directly in the `.html` files — each page is readable and self-contained.

— Generated 2025-09-05
