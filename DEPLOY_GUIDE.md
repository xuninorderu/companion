# 🚀 GitHub Pages Deployment Guide

## Step-by-Step (with screenshots)

### Step 1: Create a GitHub Repository
1. Go to [github.com/new](https://github.com/new)
2. **Repository name**: `companion-chat-app`
3. **Description**: `My customizable AI chat companion`
4. Select **Public** (required for free GitHub Pages)
5. Click **Create repository**

### Step 2: Upload Your Files

**Option A - Web Upload (Easiest):**
1. In your new repo, click **"uploading an existing file"**
2. Drag and drop these files from the folder:
   - `index.html`
   - `README.md`
   - `manifest.json`
3. Click **Commit changes**

**Option B - Git CLI:**
```bash
cd companion-chat-app
git init
git add .
git commit -m "Initial commit"
git remote add origin https://github.com/YOUR_USERNAME/companion-chat-app.git
git branch -M main
git push -u origin main
```

### Step 3: Enable GitHub Pages
1. Go to your repo's **Settings** tab (top right)
2. Scroll down to **Pages** in the left sidebar
3. Under **Source**, select **"Deploy from a branch"**
4. Select **Branch: main** and **Folder: / (root)**
5. Click **Save**

### Step 4: Wait & Access
- GitHub will show a green banner: "Your site is ready to be published at..."
- Wait **1-2 minutes** for deployment
- Visit: `https://YOUR_USERNAME.github.io/companion-chat-app`

### Step 5: Add to Phone Home Screen (PWA)

**iPhone:**
1. Open the site in Safari
2. Tap **Share** button (bottom)
3. Scroll down and tap **"Add to Home Screen"**
4. Tap **Add**

**Android:**
1. Open the site in Chrome
2. Tap **⋮ Menu** → **"Add to Home screen"**
3. Tap **Add**

---

## 🔄 Auto-Update

Once set up, every time you push changes to the `main` branch, GitHub Pages will automatically update your live site within 1-2 minutes!

## 🐛 Troubleshooting

| Problem | Solution |
|---------|----------|
| Site not showing | Make sure repo is **Public** |
| 404 error | Wait 2-3 minutes after enabling Pages |
| Images not loading | Unsplash may be rate-limited; try again later |
| Custom domain | Go to Settings → Pages → Custom domain |
