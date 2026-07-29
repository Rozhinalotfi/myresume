# Rojina Lotfi — Personal Portfolio

[![Frontend](https://img.shields.io/badge/Frontend-HTML5%20%2F%20CSS3%20%2F%20JS-orange?logo=javascript&logoColor=white)](#)
[![Deploy](https://img.shields.io/badge/Deploy-GitHub%20Pages-222?logo=github&logoColor=white)](#deploy-to-github-pages)

A fast, responsive single-page portfolio built with plain HTML, CSS, and
JavaScript. No build step, no framework, no backend — just static files ready to
serve from anywhere, including GitHub Pages.

## Features

- Responsive layout with a mobile navigation menu
- Light / dark theme toggle that remembers your choice (`localStorage`)
- Scroll-aware navbar and smooth in-page navigation
- Self-hosted Inter variable font
- Zero dependencies

## Project structure

```
.
├── index.html                     # The page
├── static/
│   ├── css/styles.css             # All styles
│   ├── js/main.js                 # Theme toggle, nav, small interactions
│   └── fonts/                     # Inter variable font
├── .nojekyll                      # Serve files as-is (skip Jekyll)
└── .github/workflows/deploy.yml   # Auto-deploy to GitHub Pages
```

## Run locally

Everything is static, so any static server works. From the project root:

```bash
python3 -m http.server 8000
```

Then open <http://localhost:8000>. You can also just open `index.html` directly.

## Deploy to GitHub Pages

This repo is preconfigured to deploy automatically.

1. Push to the `main` branch of your GitHub repository.
2. In the repository, open **Settings → Pages**.
3. Under **Build and deployment**, set **Source** to **GitHub Actions**.

Every push to `main` then rebuilds and publishes the site. The live URL shows up
in the **Actions** run summary and under **Settings → Pages**
(typically `https://<username>.github.io/<repo>/`).

> Prefer the classic flow? Instead set **Source** to
> *Deploy from a branch → main / (root)*. The included `.nojekyll` file keeps
> Pages from running the files through Jekyll.

## License

See [LICENSE](LICENSE).
