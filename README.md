# iFruit — GTA 6 Phone Recreation

Personal fan recreation of the GTA 6 iFruit phone apps.  
Open on iPhone Safari → Share → **Add to Home Screen**.

## Deploy to GitHub Pages

### Option A — New repository (recommended)

1. Create a new repository on GitHub (example name: `gta6-phone` or `ifruit`).
2. Upload **everything inside this folder** to the root of the repository  
   (index.html, apps/, icons/, screenshots/, .nojekyll, README.md).
3. Go to **Settings → Pages**.
4. Under **Source**, select **Deploy from a branch**.
5. Choose branch `main` (or `master`) and folder `/ (root)`.
6. Click **Save**.
7. Wait 1–2 minutes, then open:  
   `https://YOUR-USERNAME.github.io/REPO-NAME/`

### Option B — GitHub CLI / git

```bash
# from inside this folder
git init
git add .
git commit -m "iFruit GTA 6 phone recreation"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/REPO-NAME.git
git push -u origin main
```

Then enable Pages as described in Option A.

## Local testing

You can open `index.html` directly, but for full camera / location features use a local server:

```bash
# Python
python -m http.server 8000

# or Node
npx serve .
```

Then open `http://localhost:8000` on your phone (same Wi-Fi).

## Features

- Home screen with all apps in the correct order
- WhatUp, Scooter Bros, RydeMe, Contacts
- Camera (real device camera + filters → saves to Gallery)
- BuckMe (tap money amounts to edit)
- Fitness, Gallery, Snapmatic, News
- Weather (tries real location)
- Properties, WAiNK (camera + vehicle scan)
- Settings (tap name to edit)

Icons and layouts based on in-game screenshots.
