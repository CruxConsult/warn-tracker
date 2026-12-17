# WARN layoff tracker (proof of concept)

Live page: https://cruxconsult.github.io/warn-tracker/

**Proof of concept, not for publication.** Figures are unverified and partly AI-generated: check every piece of information against the original state notice before using it.

## How this repository works

- `dashboard/index.html` (this branch, `main`) is the dashboard page. Edit it here: the Raspberry Pi fetches it before each daily run.
- `gh-pages` is the published site. The Pi replaces it every morning (about 8:05am New York time) with one fresh commit holding the page and the day's data (`data/notices.csv`, `data/job_titles.csv`, `data/meta.json`). Don't edit `gh-pages` by hand: the next run overwrites it.

Data: US WARN notices collected by Big Local News (Stanford), with parent company, sector, site type and job titles (from Ohio and Kentucky notice letters) added by an AI model.
