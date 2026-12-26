# turingaround.github.io

Personal portfolio site, built with [Docusaurus](https://docusaurus.io/) and published at https://turingaround.github.io.

## Local development

```bash
npm ci
npm start
```

This starts a local development server and opens a browser window. Most changes show up live without restarting the server.

## Build

```bash
npm run build
```

This generates the static site into the `build` directory.

## Deployment

Every push to `main` builds the site and publishes it to GitHub Pages through `.github/workflows/deploy.yml`. Pull requests run the build only, so a broken build shows up before merging.

GitHub Pages must be set to deploy from GitHub Actions (Settings > Pages > Build and deployment > Source).
