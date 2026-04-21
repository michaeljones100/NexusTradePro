# 🚀 NexusTrade Pro — Free Deployment Guide
## Deploy to GitHub Pages (100% Free, Public & Searchable)

---

## What you need
- A free GitHub account → https://github.com/signup
- Your two files: `index.html` and `app.html`

---

## Step-by-Step (takes ~5 minutes)

### 1. Create a GitHub account
Go to https://github.com/signup and register for free.

### 2. Create a new repository
- Click the **+** button (top right) → **New repository**
- Name it exactly: `YOUR-USERNAME.github.io`
  - Example: if your username is `johnsmith`, name it `johnsmith.github.io`
- Set it to **Public**
- Click **Create repository**

### 3. Upload your files
- On the repository page, click **uploading an existing file** or **Add file → Upload files**
- Drag and drop BOTH files:
  - `index.html`
  - `app.html`
- Scroll down, click **Commit changes**

### 4. Enable GitHub Pages
- Go to your repository **Settings** tab
- Click **Pages** in the left sidebar
- Under **Source**, select **Deploy from a branch**
- Select **main** branch, **/ (root)** folder
- Click **Save**

### 5. Your site is LIVE! 🎉
After 1-2 minutes, visit:
```
https://YOUR-USERNAME.github.io
```

---

## Features of your live site

✅ **Publicly accessible** — anyone can visit the URL
✅ **Searchable** — Google will index it (index.html has SEO meta tags)
✅ **Real live prices** — BTC, ETH, SOL, XRP, LINK via CoinGecko API (updates every 30s)
✅ **User accounts** — Registration and login stored locally on each visitor's device
✅ **LINK/Chainlink** — Added as a full trading pair alongside BTC, ETH, SOL, XRP
✅ **Completely free** — GitHub Pages has no cost

---

## Live Price Details

Prices come from the **CoinGecko free API** (no API key required):
- Updates every **30 seconds**
- Shows **real GBP prices** for BTC, ETH, SOL, XRP, LINK
- Shows **real 24h % change**
- Falls back to seed prices while loading

---

## Custom Domain (Optional, still free)

If you want a custom domain like `nexustradepro.com`:
1. Buy a domain (~£10/year from Namecheap or Cloudflare)
2. In GitHub Pages settings, enter your custom domain
3. Add a CNAME DNS record pointing to `YOUR-USERNAME.github.io`

---

## Alternative Free Hosts (if you prefer)

| Platform | URL | Notes |
|----------|-----|-------|
| **Cloudflare Pages** | pages.cloudflare.com | Very fast, free |
| **Vercel** | vercel.com | Free tier, great performance |
| **Netlify** | netlify.com | Free tier, drag-and-drop deploy |
| **Render** | render.com | Free static sites |

All of these support the same drag-and-drop file upload approach.

---

## About User Data

User account data (registrations, profiles) is stored using `localStorage` in each visitor's own browser. This means:
- ✅ No backend or database needed
- ✅ Data persists on each user's device across sessions
- ✅ Users can export their portfolio as a standalone HTML file
- ℹ️ Data is not shared between different users or devices
