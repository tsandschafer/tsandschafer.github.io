# Tomas Sandschafer — Portfolio

React + Vite single-page portfolio. Includes a public résumé with phone number redacted and the supplied portrait.

## Run locally

```sh
npm install
npm run dev
```

## GitHub Pages

Create a public empty repository named YOUR-USERNAME.github.io. If updating an existing repository, copy these files over your existing working tree instead of reinitializing Git.

```sh
git init
git add .
git commit -m "Update portfolio"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/YOUR-USERNAME.github.io.git
git push -u origin main
npm run deploy
```

In repository Settings > Pages, choose Deploy from a branch, gh-pages, / (root). For future updates commit and push changes, then run npm run deploy again.

## Content

Edit src/data.js for projects, contact details and MKT 355 learning clusters. Project screenshots are optional: add the matching filenames in public/projects. GitHub and project links are intentionally blank. The contact form opens an email draft by default; set a public Formspree endpoint in data.js for direct delivery. Never put secrets in frontend code. The supplied résumé retains its original content except the redacted phone number; MUN is not featured on the site itself.
