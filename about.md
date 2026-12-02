---
layout: page
title: About
permalink: /about/
---

This repository demonstrates how to host a static **Jekyll** website using **GitHub Pages**' built-in branch publishing.

### Jekyll vs. Hugo on GitHub Pages

| Feature | Jekyll (this site) | Hugo (companion site) |
| --- | --- | --- |
| **Language** | Ruby | Go |
| **Config file** | `_config.yml` (YAML) | `hugo.toml` (TOML) |
| **Templating** | Liquid (`{% raw %}{{ content }}{% endraw %}`) | Go templates (`{{ .Content }}`) |
| **Posts folder** | `_posts/YYYY-MM-DD-slug.md` | `content/posts/slug.md` |
| **GitHub Pages setup** | Built-in branch deploy (no workflow needed) | Requires `.github/workflows/hugo.yaml` |
| **Build speed** | Fast for small/medium sites | Extremely fast (milliseconds) |
