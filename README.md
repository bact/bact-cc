# bact.cc

Source of <https://bact.cc>, built with [Hugo](https://gohugo.io/) and published by Cloudflare Pages.

## Add or update a post

To update a post, edit `content/<year>/<slug>/index.md` (a few old posts are `index.html`).
To add one, create that file:

```markdown
---
title: "My title"
date: 2027-01-31T10:00:00+07:00
url: /2027/my-slug/
categories: [misc]
tag: [hugo]
---

Text in Markdown.
```

The key is `tag`, not `tags`. A post dated in the future is not published until a build runs after that time.

Preview with `hugo server` (<http://localhost:1313>), then commit and push to `main`. The site updates by itself,
including the home, category, tag and date pages. You can also edit files directly on GitHub.

Everything else (layout, search, checks, deployment, migration) is in [docs/MAINTENANCE.md](docs/MAINTENANCE.md).
