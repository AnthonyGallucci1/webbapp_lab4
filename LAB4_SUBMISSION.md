# Lab 4 - Portfolio Application Testing & Deployment

## Student Information
- **Project**: Portfolio Web Application
- **Lab**: Lab 4 - Testing and Deployment

---

## PART I - TESTING ✅

### Unit Testing
- **Framework**: Vitest + React Testing Library
- **Test File**: `src/pages/Home.test.jsx`
- **Tests Performed**:
  1. Renders the welcome message
  2. Renders the View Projects button

**Test Results**: ✅ 2/2 tests passed

To run unit tests:
```bash
npm run test
```

### E2E Testing
- **Framework**: Cypress
- **Test File**: `cypress/e2e/portfolio.cy.js`
- **Tests Performed**:
  1. Loads the home page
  2. Navigates to projects page

**Test Results**: ✅ 2/2 tests passed

To run E2E tests:
```bash
npm run test:e2e
```

---

## PART II - PERFORMANCE OPTIMIZATION ✅

### Build Optimization
- Production build created with Vite
- Code splitting and tree-shaking enabled
- Minified CSS and JavaScript
- Gzip compression ready

**Build Stats**:
- `index.html`: 0.47 kB (gzip: 0.30 kB)
- `index.css`: 1.46 kB (gzip: 0.65 kB)
- `index.js`: 239.58 kB (gzip: 75.71 kB)

To build for production:
```bash
npm run build
```

---

## PART III - DEPLOYMENT 🚀

### Deployment Instructions

#### Option 1: Vercel (Recommended)
1. Install Vercel CLI:
   ```bash
   npm install -g vercel
   ```

2. Deploy:
   ```bash
   vercel
   ```

3. Follow prompts and deploy to production

#### Option 2: Netlify
1. Install Netlify CLI:
   ```bash
   npm install -g netlify-cli
   ```

2. Build the project:
   ```bash
   npm run build
   ```

3. Deploy:
   ```bash
   netlify deploy --prod --dir=dist
   ```

#### Option 3: GitHub Pages
1. Install gh-pages:
   ```bash
   npm install -D gh-pages
   ```

2. Add to `package.json`:
   ```json
   "homepage": "https://yourusername.github.io/portfolioapp",
   "scripts": {
     "predeploy": "npm run build",
     "deploy": "gh-pages -d dist"
   }
   ```

3. Deploy:
   ```bash
   npm run deploy
   ```

---

## PART IV - CI/CD 🔄

### GitHub Setup
1. Initialize Git repository:
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   ```

2. Create GitHub repository and push:
   ```bash
   git remote add origin https://github.com/yourusername/portfolioapp.git
   git branch -M main
   git push -u origin main
   ```

### Demonstrating CI/CD
1. Make a change to any component (e.g., update Home.jsx)
2. Create a new branch:
   ```bash
   git checkout -b update-home-page
   ```

3. Commit changes:
   ```bash
   git add .
   git commit -m "Update home page content"
   ```

4. Push to GitHub:
   ```bash
   git push origin update-home-page
   ```

5. Create Pull Request on GitHub
6. Merge to main branch
7. Deployment will automatically update (if CI/CD is configured)

---

## Application Features

### Pages
- **Home**: Welcome page with call-to-action buttons
- **Projects**: Display portfolio projects (mock data)
- **Education**: Show educational background (mock data)
- **Contact**: Contact form with validation
- **Login/Register**: Authentication pages (mock auth)
- **Admin Dashboard**: Admin-only content management (mock)

### Authentication
- **User Login**: Any email (gets user role)
- **Admin Login**: admin@example.com (gets admin role with Dashboard access)

### Mock Data
Since this is a frontend-only deployment, all backend functionality is mocked:
- Projects data
- Education data
- Authentication
- Contact form submissions

---

## Technologies Used

### Frontend
- React 19.2.0
- React Router DOM 7.9.6
- Axios 1.13.2
- React Icons 5.5.0

### Build Tools
- Vite 7.2.4
- ESLint 9.39.1

### Testing
- Vitest (Unit Testing)
- React Testing Library
- Cypress (E2E Testing)

---

## Project Structure
```
portfolioapp/
├── cypress/
│   └── e2e/
│       └── portfolio.cy.js
├── dist/                    # Production build
├── src/
│   ├── components/
│   │   └── Layout.jsx
│   ├── context/
│   │   └── AuthContext.jsx
│   ├── pages/
│   │   ├── Home.jsx
│   │   ├── Home.test.jsx
│   │   ├── Login.jsx
│   │   ├── Register.jsx
│   │   ├── Projects.jsx
│   │   ├── Education.jsx
│   │   ├── Contact.jsx
│   │   └── AdminDashboard.jsx
│   ├── test/
│   │   └── setup.js
│   ├── App.jsx
│   ├── App.css
│   ├── index.css
│   ├── main.jsx
│   └── mockData.js
├── cypress.config.js
├── vitest.config.js
├── package.json
└── index.html
```

---

## Submission Checklist

- [x] Unit tests created and passing
- [x] E2E tests created and passing
- [x] Production build optimized
- [ ] Application deployed to cloud
- [ ] GitHub repository created
- [ ] CI/CD demonstrated with branch merge
- [ ] Screenshots captured (before/after update)
- [ ] Word document with all snapshots prepared

---

## Next Steps

1. **Deploy the application** using one of the methods above
2. **Create GitHub repository** and push code
3. **Take screenshots** of:
   - Unit test results
   - E2E test results
   - Deployed application (before update)
   - Code changes in GitHub
   - Deployed application (after update)
4. **Create Word document** with all screenshots and links
5. **Submit** the document with deployment and GitHub links

---

## Support

If you encounter any issues:
- Check that `npm run dev` works locally
- Ensure all tests pass with `npm run test` and `npm run test:e2e`
- Verify build succeeds with `npm run build`
- Review deployment platform documentation

Good luck with your submission! 🎉
