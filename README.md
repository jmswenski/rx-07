# RX-07

A self-contained interactive terminal, published with GitHub Pages.

Live site: https://jmswenski.github.io/rx-07/

## Local preview

From this checkout, run:

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

Then open http://127.0.0.1:8000/ in a browser.

## Saved progress

Progress saves automatically in this browser and returns on page load, without an account. Terminal commands:

- `save` confirms the current save.
- `export` displays a recovery code to keep or transfer to another device.
- `import <code>` restores a recovery code while retaining existing discoveries.

If browser storage is unavailable, play continues in memory; use `export` before closing the page. Keep a recovery code before clearing browser data or changing site address.

## Updates and deployment

Generate the standalone production `index.html` from the separately maintained development source, commit the production changes, and push to `main`. The **Deploy to GitHub Pages** workflow publishes the site automatically. It can also be started manually from the repository's Actions tab.

The published application has no external runtime dependencies or backend. Only the site entry point, `index.html`, is published.

Readable development material, tests, and owner documentation are maintained privately and must not be committed to this public repository. Production JavaScript is obfuscated and has no source maps. The original embedded font license is retained.
