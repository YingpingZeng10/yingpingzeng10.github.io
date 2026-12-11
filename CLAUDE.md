# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A personal homepage for Yingping Zeng, built with Jekyll 4 + the **Chirpy** theme (`jekyll-theme-chirpy ~> 7.6`, installed as a gem) and deployed to GitHub Pages via Actions. Content is in English; front-matter dates use `+0800` / `Asia/Shanghai`. There is no application code, JS bundle, or Node build step in this repo — the entire codebase is Markdown, YAML, two shell scripts, and one Ruby plugin.

## Commands

```bash
bundle install                 # install gems (Ruby ~3.4 to match CI)
bash tools/run.sh              # serve locally at 127.0.0.1:4000 with live reload
bash tools/run.sh -p           # serve with JEKYLL_ENV=production
bash tools/run.sh -H 0.0.0.0   # bind to all interfaces

bash tools/test.sh             # production build + htmlproofer (the only "test")
bash tools/test.sh -c _config.yml,_config_dev.yml   # comma-separated config chain
```

`tools/test.sh` builds into `_site$baseurl` and runs `htmlproofer --disable-external`. It also supports the `_config_dev.yml` pattern Chirpy uses for local overrides; nothing else in the repo acts as a test, linter, or formatter (the `.vscode` extensions are editor-side only).

## Architecture and content model

**Theme is gem-based.** Layouts, includes, Sass, and JS live inside the `jekyll-theme-chirpy` gem, not this repo — only `_config.yml` and content are here. To change anything visual, override by placing a file at the same relative path (`_layouts/`, `_sass/`, `assets/`) rather than editing the gem. `assets/lib` is a git submodule for self-hosted static assets; it is effectively unused because `assets.self_host.enabled` in `_config.yml` is empty, and the CI checkout has `submodules: true` commented out.

**`_tabs/` is a Jekyll collection, not pages.** Each file becomes a sidebar tab at `/<slug>/` (collection permalink `/:title/`, sorted by the `order:` key in front matter). Files with an explicit `layout:` inherit Chirpy's built-in layouts (`archives`, `categories`, `tags`); `about.md` and `projects.md` carry their own Markdown body. Adding a tab means adding a file here with `icon:` (Font Awesome class) and `order:`.

**Posts use `permalink: /posts/:title/`.** The URL is derived from the filename slug, so renaming `_posts/2026-12-09-globalliner.md` silently breaks every hand-written `/posts/globalliner/` link — those exist in `_tabs/projects.md`, `_tabs/about.md`, and the post's own image path. Check for inbound links before renaming a post.

**`_plugins/posts-lastmod-hook.rb` shells out to git.** On `:posts, :post_init` it runs `git rev-list --count` / `git log -1` per post and sets `last_modified_at` when a post has more than one commit. This means local builds need real git history (no shallow/unshallowed copies) and that a post's displayed "updated" date comes from commit dates, not front matter.

**Images are referenced with absolute `/assets/...` paths** (e.g. `/assets/img/projects/globalliner/method.webp` in both the post body and its `image.path` front matter), so `baseurl: ""` must stay empty — this is a `username.github.io` user site. `tools/test.sh` appends `baseurl` when choosing the output dir, so a non-empty baseurl changes where the built site lands.

**PWA is enabled** (`pwa.enabled` / `pwa.cache.enabled`), which generates a service worker and manifest from `_config.yml`; icons live in `assets/img/favicons/` and `site.webmanifest` must stay in sync with them. The avatar is `/assets/img/myself.jpg`, set by `avatar:`.

## Deployment

`.github/workflows/pages-deploy.yml` runs on push to `main`/`master` (ignoring `.gitignore`, `README.md`, `LICENSE`) and via manual dispatch. It builds with Ruby 3.4 and `bundler-cache: true`, runs htmlproofer, uploads the Pages artifact, then deploys — a failing htmlproofer check blocks deployment, so internal links and image paths must resolve in the built site, not just in the source. Pushes to any other branch do not deploy.
