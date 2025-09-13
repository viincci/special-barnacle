# React GitHub Actions Template

A template repository with pre-configured GitHub Actions workflow for automatic deployment to GitHub Pages.

## Quick Setup

1. **Use this template** - Click "Use this template" button above
2. **Update package.json** - Add/change the homepage URL:
   ```json
   {
     "homepage": "https://yourusername.github.io/your-repo-name",
     "name": "your-repo-name",
     "version": "0.1.0"
   }
   ```
3. **Enable GitHub Pages** - Go to Settings → Pages → Source: "GitHub Actions" → Save
4. **Push to main** - Automatic deployment will start

## Included Workflow

- ✅ Automatic deployment on push to main
- ✅ Node.js 20 with legacy OpenSSL support
- ✅ Handles dependency conflicts
- ✅ Memory optimized builds
- ✅ Works with older React Scripts versions

Your React app will be automatically built and deployed to `https://yourusername.github.io/your-repo-name` on every push to the main branch.

## GitHub Actions Workflow

The template includes this workflow file at `.github/workflows/Pages.yml`:

```yaml
name: Deploy React App to GitHub Pages

on:
  push:
    branches: ["main"]
  workflow_dispatch:

permissions:
  contents: read
  pages: write
  id-token: write

concurrency:
  group: "pages"
  cancel-in-progress: false

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v4
        
      - name: Setup Node
        uses: actions/setup-node@v4
        with:
          node-version: "20"
          cache: npm
          
      - name: Setup Pages
        uses: actions/configure-pages@v4
        
      - name: Clear npm cache
        run: npm cache clean --force
        
      - name: Delete node_modules and package-lock
        run: |
          rm -rf node_modules
          rm -f package-lock.json
          
      - name: Install dependencies
        run: npm install --legacy-peer-deps
        
      - name: Build
        run: |
          echo "Starting build process..."
          CI=false npm run build
          echo "Build completed successfully!"
        env:
          NODE_OPTIONS: "--openssl-legacy-provider --max_old_space_size=4096"
        
      - name: Upload artifact
        uses: actions/upload-pages-artifact@v3
        with:
          path: ./build

  deploy:
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}
    runs-on: ubuntu-latest
    needs: build
    steps:
      - name: Deploy to GitHub Pages
        id: deployment
        uses: actions/deploy-pages@v4
```

## Troubleshooting

**Blank page?** Make sure the `homepage` field in `package.json` matches your GitHub Pages URL exactly.

**Build not deploying?** Check that GitHub Pages source is set to "GitHub Actions" in repository Settings → Pages, Set to "Build and deployment → Source → GitHub Actions". 


---

## Credits

Based on the original template from [masaditya/react-test-repo](https://github.com/masaditya/react-test-repo)
