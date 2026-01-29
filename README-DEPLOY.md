# Deploy to GitHub Pages (5 minutes)

## Step 1: Create GitHub Repo
1. Go to https://github.com/new
2. Name: `blastoise-research`
3. Public repo
4. Don't initialize with README
5. Click "Create repository"

## Step 2: Push Files
```bash
cd /home/ubuntu/clawd/tiktok-app-docs
git init
git add .
git commit -m "Initial TikTok app landing page"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/blastoise-research.git
git push -u origin main
```

## Step 3: Enable GitHub Pages
1. Go to repo Settings
2. Pages section (left sidebar)
3. Source: Deploy from branch
4. Branch: main, folder: / (root)
5. Click Save

## Step 4: Wait 2 minutes
Site will be live at: `https://YOUR-USERNAME.github.io/blastoise-research/`

## For TikTok Form
**Website URL:** `https://YOUR-USERNAME.github.io/blastoise-research/`
**Terms URL:** `https://YOUR-USERNAME.github.io/blastoise-research/terms-of-service.html`
**Privacy URL:** `https://YOUR-USERNAME.github.io/blastoise-research/privacy-policy.html`

---

**Or I can do this for you if you give me GitHub push access.**
