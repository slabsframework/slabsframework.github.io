# slabsframework.github.io

Organization root for GitHub Pages. It exists so `https://slabsframework.github.io/` redirects to the [Slabs homepage](https://slabsframework.github.io/slabs/), and so crawlers and AI agents find discovery files at the host root, where they look for them:

- `robots.txt`: crawlers ignore one under `/slabs/`.
- `llms.txt` and `.well-known/ai-catalog.json`: point to the project's own files under `/slabs/`, which carry the current release. Keep version numbers out of these so they never go stale.
- `.nojekyll`: Jekyll skips dot directories, so without it `.well-known/` would not be published.

The Slabs site itself is built from [`slabsframework/slabs`](https://github.com/slabsframework/slabs) (`site/` and `docs/`).
