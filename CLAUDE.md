# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

Personal academic website for Fengyue Lisa Zhao, built with **Hugo** + **Hugo Blox** (the `academic-cv` starter, using the `blox-tailwind` module). Nearly all work here is editing Markdown/YAML content. There is no test suite and no linter.

## Commands

```bash
hugo server                 # local preview at http://localhost:1313 (live reload)
hugo server --buildFuture   # also show future-dated posts
hugo --gc --minify          # production build into public/
npx pagefind --source public  # build the search index (CI does this after hugo)
hugo mod get -u             # update Hugo Blox modules (go.mod / go.sum)
```

The theme is pulled as Hugo Modules (see `go.mod`, `config/_default/module.yaml`), so Go must be installed for the first build. CI pins Hugo **0.136.5 extended** (`hugoblox.yaml`, `netlify.toml`, `.github/workflows/publish.yaml`); local Hugo may be newer. If a build breaks, check the version difference first.

## Deployment

Pushing to `main` triggers `.github/workflows/publish.yaml`, which rebuilds the site from source and deploys it to GitHub Pages. `netlify.toml` is an alternative config left over from the starter.

`public/` and `resources/` are committed (there is no `.gitignore`), so local builds produce large diffs across `public/`. CI ignores the committed `public/` and rebuilds it. `.DS_Store` files are tracked too.

## Content architecture

- **Config** is split across `config/_default/`: `hugo.yaml` (site-wide), `params.yaml` (theme/appearance/SEO), `menus.yaml` (top nav), `languages.yaml`, `module.yaml` (theme imports and mounts).
- **Landing pages** (`type: landing`) are built from a `sections:` list of Hugo Blox blocks in front matter, not from Markdown body text:
  - `content/_index.md` is the homepage. It has a `resume-biography-3` block (profile from `content/authors/admin/`, CV button linking to `uploads/cv.pdf`), a "Recent News" `collection` of `post` (latest 4, rendered with the custom `community/date-title` view), and "Selected Projects" (`project` folder, `featured_only: true`).
  - `content/projects.md` is the Research page: every `project`, newest first, with research-area filter buttons (custom `project-filter` block, see below).
- **News items** go in `content/post/<slug>/index.md` (page bundles). Images placed in the bundle can be referenced directly. The `date` front-matter field controls ordering on the homepage.
- **Research projects** go in `content/project/<slug>/index.md` with a `featured.png` thumbnail (the theme only picks up a file named `featured.*` in the bundle). `featured: true` makes a project appear on the homepage (`count: 6`, 3 columns). `tags` generate the `/tags/` pages.
  - `research_areas:` (list) drives the filter buttons on the Research page (`content/projects.md`, custom block `layouts/partials/blox/project-filter.html`). A project may list several areas; button order comes from `areas:` in `projects.md`, and any new area used by a project gets a button automatically. Current areas: Speech motor control, Computational modeling, Prosody & meaning.
  - For published work, set `publication:` (shown under the title) and `doi:` (adds a DOI button), and add a `<sup>` citation line at the top of the body, matching the other projects. Extra figures for the body go in `static/uploads/<slug>/`.
- **Publications & presentations** live in `data/publications.yaml` (field reference at the top of the file) and render on `content/publications.md` via the `{{< publications >}}` shortcode (`layouts/shortcodes/publications.html`). The user's name is bolded automatically; `doi`/`preprint`/`project` add link buttons. When a new paper or talk is added, also update the matching project page's citation line. If the published PDF is hosted here, check the publisher's self-archiving terms: ASA papers (JASA, JASA-EL, POMA) need the copyright notice plus "appeared in … may be found at <DOI link>" on the project page that hosts the PDF (`<p class="copyright-notice">`). The user prefers not to repeat the notice on the Publications page (the optional `notice:` YAML field exists but is unused).
- **Profile** (name, role, organizations, social `profiles:` and the bio body) lives in `content/authors/admin/_index.md`, with `avatar.png` next to it. The homepage biography block reads from here.
- **Standalone pages**: `content/teaching.md`, `content/name.md` (name pronunciation, uses `static/uploads/name.wav`), `content/CV.md`.
- **Static files** (CV PDF, slides, audio, figures) go in `static/uploads/...` and are served at `/uploads/...`. To update the CV, replace `static/uploads/cv.pdf`.

## Theme overrides

- `layouts/partials/blox/project-filter.html` is a custom block: the project card grid (reusing the theme's `article-grid` view) with research-area filter buttons. Its button styles live in `custom.css`.
- `layouts/_default/term.html` makes tag pages (`/tags/<tag>/`) use the same 3-column card grid as the Research page.
- `layouts/partials/views/community/date-title.html` is the custom list view for the news section. It shows the date and title only; the summary is commented out.
- `layouts/partials/hooks/head-end/` holds scripts injected into `<head>`.
- `assets/css/custom.css` holds typography overrides (font family and sizes).

To change theme behaviour, override the matching partial under `layouts/` rather than editing module files.
