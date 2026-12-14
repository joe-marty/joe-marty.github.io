# joemarty.com

Personal site for Joe Marty, hosted on GitHub Pages (Jekyll, GitHub-native build).

## Where to edit

| What | File |
|---|---|
| Bio text (About section) | `_includes/bio.md` |
| Existing blog posts | `_posts/YYYY-MM-DD-slug.md` |
| New blog post | new file in `_posts/` |
| Home page (certs, press, links) | `index.html` |
| Look and feel | `styles.css` |
| Header / nav / footer | `_layouts/default.html` |

## Post template

```
---
layout: post
title: "Your title"
date: 2026-12-20
description: "One-line summary shown on the blog index."
---
Markdown body here.
```

Save as `_posts/2026-12-20-your-slug.md`, then `git add . && git commit -m "post" && git push`.

## Domain

`CNAME` holds joemarty.com. Pages deploys from `main`, root.
