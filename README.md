# Pei-An (Charlotte) Chen

Academic portfolio built with [Academic Pages](https://github.com/academicpages/academicpages.github.io), based on upstream commit `c433dbd4f9f8295b9c010e33d764699220abf83b`. The template license is in LICENSE.

## Edit content

- `_config.yml` — profile, links, theme and site settings
- `_pages/about.md` — homepage introduction
- `_data/home_profile.yml` — research interests, education, work, societies and awards
- `_data/organization_logos.yml` and `images/logos/` — organization logos
- `_publications/` — one Markdown file per publication
- `_portfolio/` — projects
- `_pages/` — experience, education and CV
- `_data/navigation.yml` — navigation
- `assets/css/charlotte.css` — personal styling
- `images/Profile.jpg` — profile image

## Local preview

Install Ruby 3.3, Bundler and Node.js, then run:

```bash
bundle install
npm install --no-save --no-package-lock uglify-js
npx uglifyjs assets/js/plugins/jquery.greedy-navigation.js assets/js/_main.js assets/js/theme.js -c -m -o assets/js/main.min.js
bundle exec jekyll serve
```

Open http://localhost:4000.

## GitHub Pages

In repository Settings → Pages → Build and deployment, select **GitHub Actions**. The workflow builds on pull requests and deploys on pushes to `main`. The site URL is https://charlotteannchen.github.io/.

The original static homepage remains available in Git history.
