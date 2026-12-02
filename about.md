---
layout: single
title: "About"
permalink: /about/
author_profile: true
---

This repository demonstrates how to host a static **Jekyll** website using **GitHub Pages**' built-in branch publishing and the **Minimal Mistakes** remote theme (`mmistakes/minimal-mistakes`).

### Jekyll vs. Hugo on GitHub Pages

| Feature | Jekyll (this site) | Hugo (companion site) |
| --- | --- | --- |
| **Theme** | Minimal Mistakes (`remote_theme`) | PaperMod (Git submodule) |
| **Language** | Ruby | Go |
| **Config file** | `_config.yml` (YAML) | `hugo.toml` (TOML) |
| **Templating** | Liquid | Go templates |
| **Posts folder** | `_posts/YYYY-MM-DD-slug.md` | `content/posts/slug.md` |
| **GitHub Pages setup** | Built-in branch deploy (no workflow needed) | Requires `.github/workflows/hugo.yaml` |
