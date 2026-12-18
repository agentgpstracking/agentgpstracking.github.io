# agentgpstracking.github.io

Public hosting for interactive web previews and demos, served by GitHub Pages at
<https://agentgpstracking.github.io/>.

## Multi-project folder convention

Each published project lives in its own top-level folder named after its slug:

```
/
├── index.html        # landing page listing published previews
├── 404.html          # multi-project SPA fallback (deep links / refresh)
├── .nojekyll
└── <project-slug>/   # production build of one project (built with base /<project-slug>/)
```

A project at `/<project-slug>/` is served at `https://agentgpstracking.github.io/<project-slug>/`.

## Published projects

| Project | Path | Live URL |
|---|---|---|
| GPS WALA Marketing v2 | `gps-wala-v2/` | <https://agentgpstracking.github.io/gps-wala-v2/> |

## Single-page apps (client-side routing)

GitHub Pages serves `404.html` for unknown paths. `404.html` keeps a list of SPA
project slugs (`SPA_APPS`). If the first path segment matches a known SPA project,
e.g. `/gps-wala-v2/products`, it redirects to `/gps-wala-v2/?p=%2Fproducts` (keeping
any query string and hash). The project's `index.html` restores the original route
with `history.replaceState` before the app mounts. Other projects are unaffected
because only the first path segment is matched.

To add another SPA project, add its slug to `SPA_APPS` in `404.html`, publish its
build into `/<project-slug>/`, and add a card to `index.html`.

## Publishing GPS WALA Marketing v2

From `gps-wala-marketing-v2/` in `developer-gps/gps-wala-marketing` (branch `v2-marketing-site`):

```bash
./deploy-gh-pages.sh /workspace/agentgpstracking-pages gps-wala-v2
```

The script builds with `VITE_BASE_PATH=/gps-wala-v2/`, copies `dist/` into
`gps-wala-v2/`, and pushes. Test files (`e2e/`) and docs snapshots are not part of
the production build and are excluded from the published bundle.
