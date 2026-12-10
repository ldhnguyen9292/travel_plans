# Travel Plans

Static site: one home page listing the trips, one page per trip. No build step.

```
index.html                    home (list of plans)
2026-12-wuyanjiao/            Wuyanjiao cape (kayak or rope hike), idea
2026-12-matcha-yilan/         Matcha Mountain + Luodong night market, 5 Dec 2026
2026-11-hehuan/               Hehuanshan sunrise, 21–22 Nov 2026
render.yaml                   Render static-site config
```

## Run locally

```sh
python3 -m http.server 8000
# open http://localhost:8000
```

## Deploy on Render

1. Push this repo to GitHub.
2. Render dashboard → **New → Blueprint** → pick this repo. Render reads `render.yaml` and creates a static site.
   - Or **New → Static Site** by hand: Build command empty, Publish directory `.`
3. Every push to the deployed branch redeploys.

## Add a new plan

1. Make a folder `YYYY-MM-trip-name/` with an `index.html` (start with a `<nav><a href="../">← All plans</a></nav>` link).
2. Add a card for it in the home `index.html`.
