# 💕 Companion Chat

A fully customizable, mobile-friendly AI chat companion with an expressive animated avatar, dynamic facial expressions, and image search capabilities.

![Companion Chat Preview](https://img.shields.io/badge/Mobile%20Friendly-Yes-success)
![GitHub Pages](https://img.shields.io/badge/Hosted%20On-GitHub%20Pages-blue)

## ✨ Features

| Feature | Description |
|---------|-------------|
| 🎭 **8 Expressions** | Happy, Sad, Surprised, Flirty, Angry, Sleepy, Excited, Love — reacts to your chat sentiment |
| 👁️ **Eye Tracking** | Avatar's eyes follow your mouse cursor |
| 😊 **Blink Animation** | Realistic blinking every 3-7 seconds |
| 💕 **Floating Hearts** | Hearts float up when you say something romantic |
| 🎭 **5 Personalities** | Flirty, Caring, Witty, Shy, Dominant |
| 🎨 **8 Theme Colors** | Fully customizable color schemes |
| 🖼️ **Image Search** | Built-in Unsplash image search (free, no API key) |
| 🔊 **Voice (TTS)** | Optional text-to-speech for bot replies |
| 🎭 **Adult Mode Toggle** | Switch between SFW and flirty/adult chat |
| 📱 **PWA Ready** | Install as an app on your phone |

## 🚀 Live Demo

**[👉 Click here to try it live](https://YOUR_USERNAME.github.io/companion-chat-app)**

*(Replace `YOUR_USERNAME` with your actual GitHub username after deployment)*

## 📱 How to Use

1. **Open the app** in any browser
2. **Tap the ⚙️ gear icon** to customize:
   - Change the companion's name
   - Pick a personality (Flirty, Shy, Dominant, etc.)
   - Choose a theme color
   - Toggle voice/heart effects
3. **Chat naturally** — the avatar reacts to your sentiment!
4. **Search images** by saying "show me images of puppies" or tapping 🖼️

## 🛠️ Deploy on GitHub Pages

### Method 1: One-Click Upload (Easiest)

1. Go to [github.com/new](https://github.com/new)
2. Name it `companion-chat-app`
3. Make it **Public**
4. Click **Create repository**
5. Click **uploading an existing file**
6. Drag and drop `index.html` from this folder
7. Click **Commit changes**
8. Go to **Settings → Pages**
9. Under **Source**, select **Deploy from a branch**
10. Select **main** branch and **/ (root)** folder
11. Click **Save**
12. Wait 1-2 minutes, then visit `https://YOUR_USERNAME.github.io/companion-chat-app`

### Method 2: Git Command Line

```bash
# 1. Create a new repo on GitHub first (steps 1-4 above)

# 2. Clone this folder
cd companion-chat-app

# 3. Initialize git
git init

# 4. Add all files
git add .

# 5. Commit
git commit -m "Initial commit"

# 6. Add remote (replace YOUR_USERNAME)
git remote add origin https://github.com/YOUR_USERNAME/companion-chat-app.git

# 7. Push
git branch -M main
git push -u origin main

# 8. Enable GitHub Pages in Settings → Pages → Source: main branch
```

### Method 3: GitHub Desktop

1. Download [GitHub Desktop](https://desktop.github.com/)
2. File → Add local repository → Select this folder
3. Publish repository to GitHub (make it Public)
4. Go to repo Settings → Pages → Enable from main branch

## 🎨 Customization Guide

### Change Default Name
Edit `index.html` line ~15:
```javascript
const CONFIG = {
    name: 'YourCustomName',
    ...
};
```

### Add More Personalities
Find the `PERSONALITIES` object in the JavaScript and add your own!

### Change Avatar Hair Color
Look for `.avatar-circle::before` in the CSS and modify the gradient colors.

## 📂 File Structure

```
companion-chat-app/
├── index.html          # Main app (everything in one file!)
├── README.md           # This file
├── manifest.json       # PWA manifest
└── .github/
    └── workflows/
        └── deploy.yml  # Auto-deploy workflow
```

## 🔒 Privacy

- **No data leaves your device** — everything runs client-side
- **No API keys required** for basic image search (Unsplash)
- **No tracking, no analytics, no cookies**

## 📝 License

MIT License — feel free to fork, modify, and share!

---

Made with 💕 by you
