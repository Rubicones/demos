# demo.toggle.studio

Showcase pages with demo ads for brands we pitch. Plain static files, no build step.

| Route | Folder |
|---|---|
| `/tilvo/` | `tilvo/` |
| `/finom/` | `finom/` |
| `/` | redirects to concepts.toggle.studio |
| anything else | `404.html`, which sends the visitor on to concepts.toggle.studio |

Each folder is the demo exactly as exported: `index.html` with the page, `p/` the rendered videos (one per film × format,
some per language), `films/` the films' own pages, loaded as transparent text layers over the videos, `posters/`,
fonts and logos. All paths inside are relative, so a folder works under any route as long as the address ends with `/`
(`vercel.json` redirects `/tilvo` → `/tilvo/`).

## A new brand

1. Unzip its demo export into a new folder, e.g. `acme/` (the folder name is the route).
2. Add `{ "source": "/acme", "destination": "/acme/", "permanent": true }` to `redirects` in `vercel.json`.
3. Commit and push: Vercel publishes it at `demo.toggle.studio/acme/`.

## Run locally

```bash
npx vercel dev            # applies vercel.json (redirects, headers)
# or, without Vercel:
python3 -m http.server 4000   # then open http://localhost:4000/tilvo/ (with the slash)
```

Opening `index.html` straight from disk works too, but the text layers then talk to the page by messages (the page
handles it), and some browsers limit video loading from `file://`.

## Hosting (Vercel)

New project from this repo → Framework preset **Other**, no build command, output directory = the repo root.
Domain: Project → Settings → Domains → `demo.toggle.studio`, then a CNAME `demo` in iwantmyname with the value Vercel shows.

Search engines are kept out: `X-Robots-Tag: noindex` on every response and `robots.txt`.
