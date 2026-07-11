# Sandbox99 Maintenance Page

Static maintenance page for [sandbox99.cc](https://sandbox99.cc) hosted on GitHub Pages.

## Features

- Terminal-style animation on page load
- Dark/light theme toggle (matches main site)
- Responsive design (Bootstrap 5)
- 404 errors redirect to maintenance page
- Brand-consistent styling with sandbox99.cc

## Deploy to GitHub Pages

1. Create a new repository on GitHub (e.g., `sandbox99-maintenance`)
2. Push these files:
   ```bash
   git init
   git add index.html 404.html README.md
   git commit -m "Initial commit: maintenance page"
   git branch -M main
   git remote add origin https://github.com/YOUR_USERNAME/sandbox99-maintenance.git
   git push -u origin main
   ```

3. Enable GitHub Pages:
   - Go to repository Settings → Pages
   - Source: Deploy from branch
   - Branch: `main` / `root`
   - Save

4. Your site will be live at: `https://YOUR_USERNAME.github.io/sandbox99-maintenance/`

## Custom Domain (Optional)

To use a custom subdomain (e.g., `maintenance.sandbox99.cc`):

1. Add a `CNAME` file with your domain:
   ```bash
   echo "maintenance.sandbox99.cc" > CNAME
   ```

2. Update DNS at your registrar:
   - Type: `CNAME`
   - Name: `maintenance`
   - Value: `YOUR_USERNAME.github.io`

3. In GitHub repo Settings → Pages → Custom domain, enter `maintenance.sandbox99.cc`

## Files

- `index.html` — Main maintenance page
- `404.html` — Redirects all 404 errors to index.html
- `README.md` — This file

## Customization

Edit `index.html` to change:
- Maintenance reason (search for "System upgrades")
- Expected downtime (search for "8-12 hours")
- Contact email (search for "contact@sandbox99.cc")
- Social links (LinkedIn, GitHub URLs)

## License

MIT
