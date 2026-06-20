# So-Big-Wind-Aboard

Marketing / company landing page for **So Big Wind Technology Pte. Ltd.**, served at
[so-big-wind.cc](https://so-big-wind.cc/).

A static site — plain HTML, no build step.

## Contents

| File | Purpose |
| --- | --- |
| `index.html` | Home page |
| `privacy.html` | Privacy policy (`/privacy`) |
| `terms.html` | Terms of service (`/terms`) |
| `favicon.svg` | Site icon |
| `robots.txt` | Crawler directives |
| `sitemap.xml` | Sitemap |

## Local preview

```sh
python3 -m http.server 8000
# open http://localhost:8000
```

Pretty URLs (`/privacy`, `/terms`) are resolved by the hosting layer
(e.g. Caddy `try_files {path} {path}.html`), so locally append `.html` when
testing those pages directly.
