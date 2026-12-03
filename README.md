# Paper Column

A minimal Jekyll theme for an engineer's personal site: one paper-coloured
column, pixel-font name, serif body, projects with small line-art thumbnails,
a blog and a publications list.

Everything about "Jo Halden" is demo content. Replace it with your own.

## Run locally

```sh
bundle install
bundle exec jekyll serve
```

Open http://localhost:4000.

## Where things live

| What | File |
|---|---|
| Name, highlight lines, clock, footer links | `_config.yml` |
| Bio on the home page | `index.md` |
| Projects (one file each, sorted by `order`) | `_projects/*.md` |
| Project thumbnails (88×64 SVG) | `assets/img/projects/` |
| Blog posts (`YYYY-MM-DD-title.md`) | `_posts/` |
| Publications | `_data/publications.yml` |
| Colours, fonts, spacing | `assets/css/main.css` |
| Tab icon (pixel "J" on a 16×16 grid; `favicon.png` is a 32×32 copy of the SVG for older Safari, so change both) | `assets/favicon.svg`, `assets/favicon.png` |

Sections with no entries (no posts, no publications) are hidden.

## Deploy to GitHub Pages

Push to a repo (e.g. `username.github.io`), then in the repo go to
Settings › Pages › Source and pick **GitHub Actions**. The workflow in
`.github/workflows/pages.yml` builds and deploys on every push to `main`.
