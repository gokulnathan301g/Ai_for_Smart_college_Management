# Deploy to GitHub Pages

## Steps to host on GitHub:

1. **Create GitHub Repository:**
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   git branch -M main
   git remote add origin https://github.com/YOUR_USERNAME/smart-campus-portal.git
   git push -u origin main
   ```

2. **Enable GitHub Pages:**
   - Go to repository Settings
   - Scroll to Pages section
   - Source: GitHub Actions
   - The workflow will auto-deploy on push

3. **Access your site:**
   - URL: `https://YOUR_USERNAME.github.io/smart-campus-portal/`

## Local Development:
```bash
npm run dev
```

## Build for Production:
```bash
npm run build
```