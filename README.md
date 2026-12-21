# jiosephlee.github.io

Joseph Lee's academic website, built with the [al-folio](https://github.com/alshedivat/al-folio) Jekyll theme.

## Editing

- Bio and home page: `_pages/about.md`
- Publications: `_bibliography/papers.bib` (add `selected = {true}` to feature a paper on the home page)
- CV: `_data/cv.yml`
- Social links: `_data/socials.yml`
- Site settings: `_config.yml`

## Local preview

```bash
bundle install
bundle exec jekyll serve
```

Then open <http://localhost:4000/>. Responsive images need ImageMagick (`brew install imagemagick`).

## Deployment

Pushing to `master` runs `.github/workflows/deploy.yml`, which builds the site and publishes it to the `gh-pages` branch. GitHub Pages must be set to deploy from `gh-pages`.
