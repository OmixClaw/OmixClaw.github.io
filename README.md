# Shahzad Ahmad – academic website

Source of my personal academic website, built with the [al-folio](https://github.com/alshedivat/al-folio) Jekyll theme (MIT licence).

Live site: https://omixclaw.github.io

## How to update

- **Bio and photo:** `_pages/about.md` and `assets/img/prof_pic.jpg`
- **Publications:** `_bibliography/papers.bib` (add `selected = {true}` to show a paper on the home page)
- **Research themes:** `_projects/`
- **News:** `_news/`
- **CV page:** `_data/cv.yml`
- **Teaching:** `_pages/teaching.md`
- **Social links:** `_data/socials.yml`

Every push to `main` rebuilds the site with GitHub Actions and publishes it to the `gh-pages` branch.
