# markfortune.github.io

Source for my academic website, built with [Jekyll](https://jekyllrb.com/) and hosted on GitHub Pages.

## Where things live

| File / folder | What it is |
|---|---|
| `_config.yml` | Name, links, email, `noindex` and `show_blog` switches |
| `index.md` | Home page |
| `research.md` | Research projects |
| `luas.md` | luas software page |
| `publications.md` | Paper list |
| `about.md` | Personal page |
| `cv.md` + `assets/cv.pdf` | CV page and the PDF it links to |
| `blog.md`, `_posts/`, `_drafts/` | Blog index, published posts, unpublished drafts |
| `assets/css/style.css` | All styling (change `--accent` to recolour the site) |
| `assets/img/` | Images |
| `_layouts/` | Page templates (header, nav, footer) |

Yellow "To do" boxes mark placeholder text. Search for `class="todo"` to find any that are left.

## Preview locally (macOS)

```bash
brew install ruby                                   # once
echo 'export PATH="/opt/homebrew/opt/ruby/bin:$PATH"' >> ~/.zshrc
echo 'export PATH="$(gem env gemdir)/bin:$PATH"' >> ~/.zshrc
source ~/.zshrc

cd markfortune.github.io
bundle install                                      # once
bundle exec jekyll serve --livereload --drafts
```

Then open http://localhost:4000. Pages reload as you save. `--drafts` also shows posts in `_drafts/`.

## Writing a blog post

Create `_posts/YYYY-MM-DD-short-title.md` with front matter:

```yaml
---
layout: post
title: "My tutorial"
description: One-line summary for the blog list
math: true        # only if the post has equations
---
```

Write maths with `$$ ... $$`: inline within a sentence, or on its own lines for a display equation. Set `show_blog: true` in `_config.yml` once there's at least one post.

## Going public

1. Set `noindex: false` in `_config.yml`.
2. Make the repo public: Settings → General → Danger Zone → Change visibility.
3. Settings → Pages → Source: *Deploy from a branch*, branch `main`, folder `/ (root)`.
