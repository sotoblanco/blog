# Pastor Soto — personal website

Jekyll site for Pastor Soto, Data Engineer: production data systems, event pipelines, healthcare data.
Live at https://sotoblanco.github.io/blog/

## Structure

```
docs/
├── _config.yml          # Site config; external Substack posts + Kaggle notes live here
├── _layouts/default.html
├── _posts/              # Native posts
├── _notes/              # Notes collection
├── notes/               # Standalone note pages
├── images/
├── index.md             # Homepage
├── blog.md              # Writing index (Start here + all posts + videos)
├── notes.md             # Notes index
├── hire-me.md           # Services + testimonials + booking
└── teaching.md          # Teaching proof, offers, topics, booking
```

## Adding content

- New Substack piece: add one entry to `external_posts` in `docs/_config.yml` (title, date, external_url) the same day it publishes.
- New notebook: add one entry to `external_notes` in `docs/_config.yml`.
- Native post: create `docs/_posts/YYYY-MM-DD-title.md` with front matter.

## Running locally

```bash
cd docs
bundle install
bundle exec jekyll serve
```

Visit http://localhost:4000

## Deployment

GitHub Pages builds from `docs/` on push to `main`.
