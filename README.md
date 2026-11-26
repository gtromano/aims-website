# AIMS website

Source for the website of AIMS (AI in the Mathematical Sciences), an informal series of sessions in the School of Mathematical Sciences, Lancaster University.
It is built with [Quarto](https://quarto.org) and published on GitHub Pages.
Every push to `main` rebuilds and republishes the site in about a minute.

## Add a session

This is the job you will do most often.

1. Copy the folder `talks/_template/` to `talks/YYYY-MM-DD-short-name/`, for example `talks/2027-01-14-llms-for-proofs/`.
2. In the new `index.qmd`, fill in the fields at the top (`title`, `author`, `date`, `time`, `location`, `description`) and paste the abstract.
3. Commit and push.

You never edit the Schedule or Past sessions pages by hand.
Both are generated from the `date` field.
A session shows on the home page and under **Schedule** until its date, then moves to **Past sessions** on its own.
Visitors' browsers check the date, so this happens without a rebuild.

## Add materials after a session

1. Put the files in `talks/<session>/materials/`.
2. List them under **Materials** in that session's `index.qmd`. The template has examples in a comment.
3. Set `materials: true` at the top of the same file. This adds a "Materials available" badge in the lists.

Files in `materials/` are published as they are and never rendered, so notebooks, `.md`, `.R` and `.py` files are all safe to add.
For large files such as recordings, upload them elsewhere (for example OneDrive) and link to them.
GitHub rejects files over 100 MB.

## Edit other pages

| What | File |
|---|---|
| Home page (intro, when and where, contact) | `index.qmd` |
| Resources (programmes, tools, links) | `resources.qmd` |
| Guidance for speakers | `contribute.qmd` |
| Menu, footer, site title | `_quarto.yml` |
| Colours and fonts | `assets/aims.scss` |
| Look of the session cards | `assets/talks.ejs` (layout), `assets/aims.scss` (style) |
| Downloadable files (e.g. the one-slide PDF) | `files/` |

## Preview locally

```bash
quarto preview
```

Quarto ships with RStudio and Positron.
If `quarto` is not on your PATH, use `/usr/lib/rstudio/resources/app/bin/quarto/bin/quarto preview`, or install it from <https://quarto.org>.

## One-time GitHub setup

1. Create a repository on GitHub (for example `aims`) and push this folder to its `main` branch.
2. In the repository, go to **Settings → Pages → Build and deployment** and set **Source** to **GitHub Actions**.
3. The site will be at `https://<github-user>.github.io/<repository>/`.

To let co-organisers or speakers edit, add them under **Settings → Collaborators**.
Speakers without access can still send a pull request, or email their files to the organiser.

## How it works

- `talks/*/index.qmd`: one page per session. Folders starting with `_` are never published.
- `schedule.qmd`, `past.qmd` and the "Next session" box on `index.qmd` are Quarto *listings* of `talks/*/index.qmd`.
  They all use the template `assets/talks.ejs`, with a `mode` of `upcoming`, `past` or `next`.
- `assets/_talk-lists.html` repeats the upcoming/past split in the browser, using the visitor's own date.
- `assets/aims-banner.svg` is the AIMS banner. `assets/aims-bot.svg`, one of its robots, is the favicon.
- `.github/workflows/publish.yml` renders the site and deploys it to GitHub Pages.
