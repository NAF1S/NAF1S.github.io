# Lokman Sharif — Portfolio & Blog

A single-page portfolio and blog built with **Jekyll**, using the
[Jon Barron](https://jonbarron.info/) academic template layout. Deploys to GitHub Pages
automatically — no frameworks, no build tooling beyond Jekyll itself.

## Project structure

```
.
├── _config.yml              # Site title, description, plugins, permalinks
├── index.html               # Home page (intro, education, skills, achievements, projects)
├── blog.html                # Blog listing page (served at /blog/)
├── stylesheet.css           # All styles (Lato, 800px centered table layout, mobile breakpoint)
├── favicon.svg              # Site icon
├── images/                  # Profile photo and logos
├── cv/                      # CV PDF linked from the intro
├── _layouts/
│   ├── default.html         # Shared shell for blog pages
│   └── post.html            # Single blog post layout
└── _posts/                  # ← Put blog posts here
```

## How to add a blog post

1. Create a file in `_posts/` named `YYYY-MM-DD-your-title.md` (the date controls ordering).
2. Add this front matter at the top, then write Markdown below it:

```markdown
---
layout: post
title: "My New Post"
description: "Short summary shown on the blog list."
tags:
  - backend
---

Your post content in Markdown...
```

That's it — the post automatically appears on the blog page.

## How to edit your info

Everything lives in `index.html`, in the same order it appears on the page:

| Section          | Where to edit                                  |
| ---------------- | ---------------------------------------------- |
| Intro + links    | First `.content-table` (name, bio, Email/CV/Github/Codeforces) |
| What I Do        | `.section-copy` block                          |
| Education        | Education table (logo + degree + dates)        |
| Technical Skills | `.stack-table` rows                            |
| Achievements     | `.achievement-table` rows                      |
| Projects         | `.project-table` rows                          |
| Writing          | Link to `blog/`                                |

## Assets to replace

The repo ships with placeholders so the layout renders immediately:

- `images/profile.svg` — replace with your photo (e.g. `images/profile.jpg`, then update the
  two `images/profile.svg` references in `index.html`).
- `images/du-logo.svg` — replace with the University of Dhaka seal if you have a licensed copy.
- `cv/Lokman_Sharif_CV.pdf` — your CV, linked from the intro.

## Run locally (optional)

Requires Ruby 3+ and Bundler:

```bash
bundle install
bundle exec jekyll serve
```

Then open http://localhost:4000

## Deploy to GitHub Pages

The repo is a GitHub Pages user site (`NAF1S.github.io`), so deployment is just pushing to `main`:

```bash
git add .
git commit -m "Update portfolio"
git push origin main
```

GitHub Pages builds and publishes automatically at **https://naf1s.github.io**.

## Credits

Layout based on the [Jon Barron](https://jonbarron.info/) academic website template.
