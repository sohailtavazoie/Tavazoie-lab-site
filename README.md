# Tavazoie Lab Website

A [Quarto](https://quarto.org) site for the Tavazoie Laboratory of Systems Cancer Biology at The Rockefeller University.

## Quick start

### 1. Install Quarto

Download from <https://quarto.org/docs/get-started/> (free, all platforms). No account needed.

### 2. Preview locally

From the project root:

```bash
quarto preview
```

This opens the site at `http://localhost:4444` (or similar) and live-reloads as you edit. This is the fastest way to see your changes.

### 3. Build the static site

```bash
quarto render
```

This writes the full site to the `_site/` directory. That folder contains plain HTML/CSS/JS and can be deployed anywhere static files are served.

## File structure

```
.
├── _quarto.yml            # Site-wide config: nav, footer, theme
├── styles.scss            # Main theme — typography, colors, components
├── extra.css              # Page-specific CSS (hero, highlights, etc.)
├── index.qmd              # Homepage
├── research.qmd           # Research themes (anchors: #genetics, #therapeutics, #trna, #neuroscience)
├── people.qmd             # Current members
├── publications.qmd       # Featured + full publication list
├── news.qmd               # Auto-aggregates posts/ as a chronological listing
├── alumni.qmd             # Alumni and where they've gone
├── join.qmd               # Recruiting page
├── posts/                 # One .qmd per news item — picked up automatically
│   └── 2026-01-nature-paper.qmd
└── images/
    ├── hero-research.svg  # Hero image (replace with real micrograph)
    ├── translation-graphic.svg
    ├── people/            # Member headshots (filename = e.g. sohail.jpg, ross.jpg)
    ├── posts/             # News post images
    └── pubs/              # Publication visual abstracts
```

## Common edits

### Adding a news item

Create a new file in `posts/`, e.g. `posts/2026-03-new-paper.qmd`:

```yaml
---
title: "Your headline"
description: "One-sentence summary that shows on the news listing."
author: "Tavazoie Lab"
date: "2026-03-15"
categories: [publication, neuroscience]
image: ../images/posts/2026-03-cover.jpg
---

Your body content goes here in plain Markdown.
```

It will appear on `/news.qmd` automatically — no other file needs to change.

### Adding a new lab member

Open `people.qmd`, find the section that matches their role (Postdocs, Graduate Students, etc.), and copy an existing `::: {.member-card}` block. Drop a square headshot into `images/people/`.

### Updating publications

`publications.qmd` is currently maintained by hand. To add a new featured publication, copy a `::: {.pub-featured}` block. To add a list entry, copy a `::: {.pub-list-entry}` block under the right year.

If you want this to auto-update from a BibTeX file or Google Scholar instead, Quarto supports a [listings-from-bibliography](https://quarto.org/docs/websites/website-listings.html) workflow — happy to migrate to that later.

### Replacing the placeholder hero image

The current `images/hero-research.svg` is a stylized placeholder. Replace it with a real lab micrograph (JPG or PNG, ~1500px wide, square or 4:5 aspect ratio works best). Update the reference in `index.qmd`:

```markdown
![](images/hero-research.jpg){fig-alt="Description"}
```

### Changing colors or typography

Edit `styles.scss`. The key variables are at the top under `/*-- scss:defaults --*/`. Change `$accent` to swap the crimson highlight. Change `$font-family-serif` to swap the headline typeface.

## Deployment

The `_site/` folder produced by `quarto render` is a complete static site. You have a few options, in order of simplicity:

### Option 1: Netlify (recommended for non-developers)

1. Create a free account at <https://netlify.com>.
2. From the Netlify dashboard, drag and drop your project folder onto the deploy area.
3. Netlify gives you a URL like `tavazoie-lab.netlify.app` immediately.
4. Once you're ready, point `tavazoie-lab.org` at Netlify under Domain Settings.

Subsequent updates: drag and drop again, or connect Netlify to a GitHub repo so it auto-deploys on every push.

### Option 2: GitHub Pages (free, but needs a GitHub account)

1. Create a GitHub repo (public or private with Pages enabled).
2. Push this project to the repo.
3. Add the included `.github/workflows/publish.yml` file (created automatically with `quarto publish gh-pages`).
4. Quarto can publish for you with one command:

```bash
quarto publish gh-pages
```

It builds the site and pushes the result to the `gh-pages` branch, which GitHub serves.

### Option 3: Quarto Pub (simplest)

Quarto has its own free hosting:

```bash
quarto publish quarto-pub
```

Gets you a URL like `tavazoie-lab.quarto.pub` in one command. Easy for a quick staging deployment.

## Migration plan: staging the new site before canceling Wix

Recommended sequence so the current site stays live throughout:

1. **Build and preview locally** — `quarto preview` until you're happy with content and design.
2. **Deploy to a staging URL** — push to Netlify or Quarto Pub. This gives you a working URL like `tavazoie-lab.netlify.app` that doesn't touch your `tavazoie-lab.org` domain.
3. **Share the staging URL** with lab members and trusted readers for feedback. Iterate.
4. **When ready**, change the DNS for `tavazoie-lab.org` to point at the new host (Netlify provides exact instructions; it's typically a single CNAME or A record change). DNS propagation takes a few hours.
5. **Cancel Wix** once the new site is live on the real domain.

There is no downtime in this sequence — the Wix site keeps serving `tavazoie-lab.org` until you flip DNS.

## Maintenance burden

Realistically: 30 minutes to add a news item or a new lab member, including the image. Major redesigns are easy because everything important is in `styles.scss`.

If editing Markdown directly feels heavy, you can edit `.qmd` files in any text editor (VS Code is free and good), in a GitHub web interface, or in a Quarto-aware editor like RStudio or Positron.

## Questions

For Quarto syntax: <https://quarto.org/docs/websites/>.
For deployment troubleshooting, the Quarto docs at <https://quarto.org/docs/publishing/> cover all the major hosts.
