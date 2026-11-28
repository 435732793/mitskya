# mitskya

Ren Yuanlong’s personal site covers backend engineering, distributed systems, and technical leadership. It uses static HTML and CSS with no install or build step.

## Preview locally

Open `index.html` directly, or run a local server from the repository root.

```sh
python3 -m http.server 4173 --bind 127.0.0.1
```

Open <http://127.0.0.1:4173/>.

## GitHub Pages

The site is ready to serve from the repository root. To publish it, set GitHub **Settings → Pages → Build and deployment** to **Deploy from a branch**, then select `main` and `/ (root)`. The project URL will be <https://435732793.github.io/mitskya/> once GitHub Pages has deployed it. Relative asset paths support the `/mitskya/` project prefix.

Edit content in `index.html` and styles in `assets/site.css`. The lead image is `assets/systems-knot.webp`.
