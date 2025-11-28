# DEPLOYMENT INSTRUCTIONS

## Quick Deployment Guide for Lab 4

Your application is **ready to deploy**. All tests are passing, the build is optimized, and Git is initialized.

---

## Option 1: Deploy to Vercel (RECOMMENDED - Easiest)

### Step 1: Install Vercel CLI
```bash
npm install -g vercel
```

### Step 2: Login to Vercel
```bash
vercel login
```
- Follow the prompts to authenticate with your email or GitHub

### Step 3: Deploy
```bash
vercel
```
- Answer the setup questions:
  - Set up and deploy? **Y**
  - Which scope? Select your account
  - Link to existing project? **N**
  - What's your project's name? **portfolioapp** (or your choice)
  - In which directory is your code located? **./** (press Enter)
  - Want to override settings? **N**

### Step 4: Deploy to Production
```bash
vercel --prod
```

**Your app will be live at:** `https://portfolioapp-[random].vercel.app`

---

## Option 2: Deploy to Netlify

### Step 1: Install Netlify CLI
```bash
npm install -g netlify-cli
```

### Step 2: Build the Project
```bash
npm run build
```

### Step 3: Login to Netlify
```bash
netlify login
```

### Step 4: Deploy
```bash
netlify deploy --prod --dir=dist
```

**Your app will be live at:** `https://[random].netlify.app`

---

## Option 3: Deploy to GitHub Pages

### Step 1: Install gh-pages
```bash
npm install -D gh-pages
```

### Step 2: Update package.json
Add these lines to your `package.json`:
```json
"homepage": "https://YOUR_GITHUB_USERNAME.github.io/portfolioapp",
"scripts": {
  "predeploy": "npm run build",
  "deploy": "gh-pages -d dist"
}
```

### Step 3: Create GitHub Repository
1. Go to https://github.com/new
2. Create a new repository named "portfolioapp"
3. Don't initialize with README (we already have files)

### Step 4: Push to GitHub
```bash
git remote add origin https://github.com/YOUR_USERNAME/portfolioapp.git
git branch -M main
git push -u origin main
```

### Step 5: Deploy
```bash
npm run deploy
```

### Step 6: Enable GitHub Pages
1. Go to your repository on GitHub
2. Click Settings → Pages
3. Source should be set to "gh-pages" branch
4. Your site will be published at: `https://YOUR_USERNAME.github.io/portfolioapp`

---

## After Deployment - Complete CI/CD Demonstration

### Step 1: Make a Change
Edit `src/pages/Home.jsx` and change the welcome message:
```jsx
<h1 style={{ fontSize: '3rem', marginBottom: '20px', color: 'var(--primary-color)' }}>
    Welcome to My Updated Portfolio  {/* Changed! */}
</h1>
```

### Step 2: Create a Branch
```bash
git checkout -b update-welcome-message
```

### Step 3: Commit Changes
```bash
git add .
git commit -m "Update welcome message on home page"
```

### Step 4: Push to GitHub
```bash
git push origin update-welcome-message
```

### Step 5: Create Pull Request
1. Go to your GitHub repository
2. Click "Compare & pull request"
3. Add description: "Updated welcome message for better user engagement"
4. Click "Create pull request"

### Step 6: Merge Pull Request
1. Review the changes
2. Click "Merge pull request"
3. Click "Confirm merge"

### Step 7: Verify Auto-Deployment
- **Vercel/Netlify**: Automatically redeploys when you merge to main
- **GitHub Pages**: Run `npm run deploy` again

### Step 8: Take Screenshots
1. **Before Update**: Screenshot of original home page
2. **GitHub PR**: Screenshot of pull request
3. **After Update**: Screenshot of updated home page

---

## Verification Checklist

After deployment, verify:
- ✅ Home page loads
- ✅ Navigation works (Projects, Education, Contact)
- ✅ Projects page shows 3 projects
- ✅ Education page shows 2 entries
- ✅ Contact form displays
- ✅ Login page accessible
- ✅ No console errors

---

## What to Submit

1. **Deployed App URL**: [Copy from Vercel/Netlify/GitHub Pages]
2. **GitHub Repository URL**: https://github.com/YOUR_USERNAME/portfolioapp
3. **Word Document** with screenshots of:
   - Unit test results (already have)
   - E2E test results (already have)
   - Deployed application pages
   - GitHub repository
   - Pull request
   - Before/after CI/CD update

---

## Troubleshooting

### Build Fails
```bash
npm run build
```
Check for errors and fix them before deploying.

### Tests Fail
```bash
npm run test
npm run test:e2e
```
Ensure all tests pass before deployment.

### Deployment Issues
- Check that `dist` folder exists after build
- Verify package.json has correct scripts
- Ensure Git repository is clean

---

## Need Help?

All your files are ready:
- ✅ Tests passing (2/2 unit, 2/2 E2E)
- ✅ Build optimized (~76 kB gzipped)
- ✅ Git initialized and committed
- ✅ Screenshots captured
- ✅ Documentation complete

Just follow the deployment steps above!
