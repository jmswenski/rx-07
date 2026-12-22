# RX-07

A self-contained browser experience, published with GitHub Pages.

Live site: https://jmswenski.github.io/rx-07/

## Local preview

From this checkout, run:

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

Then open http://127.0.0.1:8000/ in a browser.

## Updates and deployment

Edit `index.html`, commit the changes, and push to `main`. The **Deploy to GitHub Pages** workflow publishes the site automatically. It can also be started manually from the repository's Actions tab.

There are no dependencies to install or application build steps. The deployment packages only `index.html` and `.nojekyll`.

The initial `index.html` is preserved exactly as supplied in `RX-07.zip`, including its embedded font license, styles, and JavaScript.
