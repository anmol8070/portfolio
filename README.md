# Anmol – Portfolio 3.0

A single-file portfolio (`index.html`). No build step, no npm, no React needed.

## Put it on https://anmol8070.github.io/portfolio/

### Option A – GitHub website only (easiest)
1. Open https://github.com/anmol8070/portfolio
2. Delete the old files: `src`, `public`, `package.json`, `package-lock.json` and the `.github` folder (it holds an old React deploy script). Open each file, click the bin icon, commit.
3. Click **Add file > Upload files** and drag in `index.html` and `.nojekyll` from this zip. Commit to `main`.
4. Go to **Settings > Pages**. Under "Build and deployment" choose **Deploy from a branch**, branch **main**, folder **/ (root)**, then Save.
5. Wait 1-2 minutes. Hard refresh the site.

### Option B – Command line
```
git clone https://github.com/anmol8070/portfolio.git
cd portfolio
git rm -r src public package.json package-lock.json .github
# copy index.html and .nojekyll from this zip into this folder
git add .
git commit -m "Portfolio 3.0 - developer universe"
git push origin main
```
Then do step 4 above (Settings > Pages > main / root).

Why Settings > Pages must change: your old site was published from the `gh-pages` branch by `npm run deploy`. The new site is plain HTML, so Pages should serve `main` / root instead. You can leave the old `gh-pages` branch alone or delete it later.

## Things to edit in index.html (search for these words)
- `Build REST APIs and admin panels in Laravel` – your Reapmind bullet points
- `Present` next to Reapmind – put your start date, e.g. `Nov 2025 – Present`
- `anmolnandavadekar@gmail.com`, `+91 8857817038` – contact details
- The projects ring: each `class="c3"` card holds a title, description and GitHub link
- Sugarcane card currently links to the Tourist-management-System repo (as in the old site) – change its `href` if needed
