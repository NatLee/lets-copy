[Back to the README](../README.md)

# Development

You need Node.js 20 or newer, but only for the checks. The extension itself has no build step and no
dependencies.

```bash
npm test         # service worker against a fake chrome.* API, plus tests for the checker
npm run check    # manifest, every referenced file and icon, no inline/remote scripts,
                 # syntax, permission and remote-host allowlists
```

The Validate workflow runs both on every pull request.

To try the unlock by hand, serve the demo page and open it with the unpacked extension loaded:

```bash
npm run demo     # http://localhost:18006/
```

[`test/fixtures/demo-page.html`](../test/fixtures/demo-page.html) blocks copying in seven common ways;
the comment at its top lists them. `node docs/images/src/screenshots.mjs` serves the same page, loads
the extension in Edge or Chrome (whichever is installed; set `BROWSER` to pick one) and retakes the
README screenshots. `hero.html` and `how-it-works.html` are rendered with a headless browser; the
command is in each file's header.

```
src/
├── manifest.json   Manifest V3: popup, service worker, shortcut, permissions
├── background.js   service worker: the site list, Always on, script registration, toolbar icon
├── enable.js       the unlock itself, injected into pages
├── popup.html      the popup
├── popup.css       styles, light and dark
├── popup.js        popup logic
└── icons/          toolbar and store icons (check mark = on, copy symbol = off)
test/               node:test tests (fake-chrome.js is the chrome.* stand-in)
test/fixtures/      demo-page.html, the copy-protected page used by tests, demo and screenshots
scripts/            check-extension.js (policy: extension-policy.json), demo-server.mjs, lib/browser.mjs
docs/images/src/    sources for the README images
```

### Packaging and releases

`bash package.sh` (or `.\package.ps1` on Windows PowerShell) builds `lets-copy-vX.Y.Z.zip` at the repo
root, the same file the build workflow makes.

To release, bump `version` in `src/manifest.json`, commit, and run `./release.sh` (or `.\release.ps1`).
The script refuses to tag a version that already exists, pushes the branch, then creates and pushes
an annotated `vX.Y.Z` tag. The [build workflow](../.github/workflows/build.yml) checks that the tag
matches the manifest, runs the tests, builds the ZIP, and creates a GitHub Release with it attached.
If a `CRX_PRIVATE_KEY` secret is set, it attaches a signed `.crx` too. Upload the ZIP in the
[Chrome Web Store developer dashboard](https://chrome.google.com/webstore/devconsole) to ship it.
