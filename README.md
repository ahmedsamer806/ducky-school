# Ducky School website

Marketing site and interactive demo for Ducky School, a white-label school
management platform (learning, grades, attendance, fees and bus tracking).
Arabic and English.

The whole site is one static file: `site/index.html`. There is no build step.

## Deploy

Every push to `main` runs `.github/workflows/deploy.yml`, which publishes the
`site/` folder to GitHub Pages. In the repo settings, Pages must use
**GitHub Actions** as its source.

The site is at `https://<your-username>.github.io/<repo-name>/`.

## Edit

Change `site/index.html`, commit and push. Contact details are near the end of
the file (search for `ahmed.samer806` and `201032516370`).
