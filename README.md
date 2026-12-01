# SLD Apps — Developer Website & Privacy Policy Hub

Multi-app static website for **SLD (Steven Leary)** designed to host:
- **`/`** — Developer Home Page (for Google Play Console *Developer Website*)
- **`/voltspool/`** — VoltSpool App Info & Illustrated How-To Guide
- **`/voltspool/privacy.html`** — Official VoltSpool Privacy Policy URL (for Google Play Console)
- **`/privacy.html`** — General SLD Developer Privacy Policy
- **Future Apps** — Just add `/<app-slug>/index.html` + `/<app-slug>/privacy.html` and add a card to `index.html`!

---

## Before Pushing: Update Your Support Email (10 Seconds)
Search and replace `YOUR-SUPPORT-EMAIL@EXAMPLE.COM` with your real support email in:
- `index.html`
- `privacy.html`
- `voltspool/index.html`
- `voltspool/privacy.html`

---

## Deploy 100% FREE Forever on GitHub + Cloudflare Pages (3 Minutes)

### Step 1 — Push to a New GitHub Repo
1. Go to [github.com/new](https://github.com/new) and create a new repository named **`sld-web`** (Public or Private — Cloudflare Pages works with both!). Do **not** tick "Add a README".
2. In PowerShell inside `D:\Development\sld-web`, run the two commands GitHub shows you:
   ```powershell
   cd D:\Development\sld-web
   git branch -M main
   git remote add origin https://github.com/<YOUR-GITHUB-USERNAME>/sld-web.git
   git push -u origin main
   ```

### Step 2 — Connect to Cloudflare Pages (Free Tier = £0/month Forever!)
1. Sign up free at [dash.cloudflare.com](https://dash.cloudflare.com) → **Workers & Pages → Create → Pages → Connect to Git**.
2. Authorize GitHub and select your **`sld-web`** repository.
3. Project settings:
   - **Project name:** `sld-apps` *(gives you `https://sld-apps.pages.dev`!)*
   - **Production branch:** `main`
   - **Framework preset:** `None`
   - **Build command:** *(leave blank)*
   - **Build output directory:** `/` *(root folder)*
4. Click **Save and Deploy** — live globally with free HTTPS in ~20 seconds!

### Step 3 — Paste Your Live URLs Into Google Play Console
- **Developer Website:** `https://sld-apps.pages.dev/`
- **VoltSpool Privacy Policy URL:** `https://sld-apps.pages.dev/voltspool/privacy.html`
- **VoltSpool User Guide (for Store description / YouTube):** `https://sld-apps.pages.dev/voltspool/`

*(Every future `git push` to GitHub automatically redeploys your site on Cloudflare Pages in ~15 seconds!)*

---

## How to Add Future Apps Later
1. Create a new folder `D:\Development\sld-web\<new-app>\` with `index.html` and `privacy.html`.
2. Add its icon/screenshots under `D:\Development\sld-web\assets\<new-app>\`.
3. Duplicate the VoltSpool `<article class="card">` in `index.html` for your new app.
4. `git add . && git commit -m "Add <new-app>" && git push` — Cloudflare deploys it automatically!
