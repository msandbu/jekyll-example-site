# Jekyll Example Site

An example static website built with [Jekyll](https://jekyllrb.com/) and deployed natively to **GitHub Pages** directly from the `main` branch (no custom GitHub Actions workflow required).

- **Live site:** https://msandbu.github.io/jekyll-example-site/
- **Companion Hugo site:** https://msandbu.github.io/hugo-example-site/

## Project Structure

- `_config.yml` — Site configuration and navigation links
- `_layouts/` — Liquid HTML layouts (`default.html`, `home.html`, `post.html`, `page.html`)
- `_posts/` — Blog posts named `YYYY-MM-DD-slug.md`
- `index.md`, `posts.md`, `about.md` — Top-level Markdown pages
- `assets/css/style.css` — Light/dark responsive stylesheet

## Local Development

Install Ruby & Jekyll, then run:

```bash
jekyll serve --livereload
```
