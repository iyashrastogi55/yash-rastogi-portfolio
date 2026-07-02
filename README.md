# Yash Rastogi — Portfolio Website

A single-page portfolio site built for the AI Tools Assignment, combining:

- **Layout & build** — Claude (this conversation), following the frontend-design brief for a research-desk aesthetic (ticker tape, timeline, performance chart) rather than a generic template.
- **Copy** — About Me bio and section copy rewritten from the resume/LinkedIn content into a professional, under-150-word bio plus supporting sections.
- **Portrait** — your existing headshot (`assets/headshot.jpg`), placed and framed within the design.

## What's inside
```
portfolio/
└── index.html   ← the entire site — HTML, CSS, JS, and both images
                     (headshot + QR code) embedded directly in the file
```
Everything is self-contained in one file, so there's no `assets` folder to keep track of and no broken image paths — it works the same whether you open it locally, upload it standalone, or serve it from any host.

## How to publish it live on GitHub Pages

1. **Create a new repository** on GitHub — e.g. `yash-rastogi-portfolio`. Keep it Public (GitHub Pages on the free tier requires a public repo, unless you're on GitHub Pro/Team).
2. **Upload the file.** Easiest way with no command line:
   - Open your new repo → click **"Add file" → "Upload files"**
   - Drag in `index.html`
   - Commit directly to the `main` branch
3. **Turn on Pages:**
   - Go to **Settings → Pages** (left sidebar)
   - Under "Build and deployment" → Source, select **Deploy from a branch**
   - Branch: `main`, folder: `/ (root)` → **Save**
4. Wait 1–2 minutes. GitHub will show a live URL, typically:
   ```
   https://<your-github-username>.github.io/yash-rastogi-portfolio/
   ```
5. That's the link you submit for the assignment.

### If you'd rather use git from a terminal
```bash
git init
git add .
git commit -m "Portfolio site"
git branch -M main
git remote add origin https://github.com/<your-username>/yash-rastogi-portfolio.git
git push -u origin main
```
Then enable Pages as in step 3 above.

## Editing later
Everything lives in one file, `index.html`. Useful places to look:
- Ticker stats → `const tickerData` near the bottom of the file
- Bio / About text → the `#about` section
- Experience timeline → the `#experience` section
- Contact details → the `#contact` section

No build tools, no dependencies to install — just edit and re-upload (or `git push`) to update the live site.
