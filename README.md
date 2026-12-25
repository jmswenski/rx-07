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

## Public relay

The terminal supports public chat with automatically assigned anonymous names:

- `chat` reads recent messages.
- `say <message>` sends a public message.
- `who` shows active and away visitors.
- `chat off` / `chat on` mutes or restores live message display.
- `chat retry` safely retries an unconfirmed message.

Connections, public messages and structured game activity are retained for 30 days. Activity records are visible only to the operator; puzzle answers and raw terminal commands are not collected. Names identify a browser, not a verified person. Local puzzles and saved progress remain available if the relay is offline.

## Updates and deployment

Generate the standalone production `index.html` from the separately maintained development source, commit the production changes, and push to `main`. The **Deploy to GitHub Pages** workflow publishes the site automatically. It can also be started manually from the repository's Actions tab.

The game remains a self-contained HTML build. Its optional public relay uses a separate Go service on AWS Elastic Beanstalk. Only the site entry point, `index.html`, is published by the Pages workflow.

Readable development material, tests, and owner documentation are maintained privately and must not be committed to this public repository. Production JavaScript is obfuscated and has no source maps. The original embedded font license is retained.
