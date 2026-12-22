<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/images/hero-dark.webp">
    <img src="docs/images/hero-light.webp" alt="The same copy-protected blog post without Let's Copy (dragging selects nothing, copying gives a 'not allowed' notice, no right-click menu) and with it (the paragraph is selected and a 'Let's Copy 已啟用' toast shows)">
  </picture>
</p>

<p align="center">
  <a href="https://github.com/NatLee/lets-copy/actions/workflows/validate.yml"><img src="https://github.com/NatLee/lets-copy/actions/workflows/validate.yml/badge.svg" alt="Validate"></a>
  <a href="https://chromewebstore.google.com/detail/lets-copy/ggibadcfmilllfefhfbpifbamabehfdd"><img src="https://img.shields.io/chrome-web-store/v/ggibadcfmilllfefhfbpifbamabehfdd?label=Chrome%20Web%20Store" alt="Chrome Web Store version"></a>
  <a href="https://chromewebstore.google.com/detail/lets-copy/ggibadcfmilllfefhfbpifbamabehfdd"><img src="https://img.shields.io/chrome-web-store/users/ggibadcfmilllfefhfbpifbamabehfdd" alt="Chrome Web Store users"></a>
  <a href="https://github.com/NatLee/lets-copy/releases/latest"><img src="https://img.shields.io/github/v/release/NatLee/lets-copy?display_name=tag&sort=semver" alt="Latest release"></a>
  <a href="LICENSE"><img src="https://img.shields.io/github/license/NatLee/lets-copy" alt="License: MIT"></a>
</p>

Let's Copy is a browser extension for Chrome and Edge that gives you back text selection, copy and
the right-click menu on websites that switch them off. Turn it on for a site with one click or
`Alt+Shift+C`, and it stays on for that site from then on. Or switch on **Always on** for every site.
It runs entirely in your browser: no account, no tracking, and nothing is sent anywhere.

## Why Let's Copy

- **One click per site**: turn it on with the toolbar button or `Alt+Shift+C`, and it stays on for that site.
- **Works on stubborn sites**: it can also protect Ctrl+C / ⌘C where a page cancels the shortcut itself.
- **Always on**, if you'd rather unlock everything.
- **Private**: no account, no tracking, and nothing is sent anywhere. See [PRIVACY.md](PRIVACY.md).

## Install

Get [Let's Copy from the Chrome Web Store](https://chromewebstore.google.com/detail/lets-copy/ggibadcfmilllfefhfbpifbamabehfdd).
Edge can install it from the same page once you turn on *Allow extensions from other stores*.

Prefer to load it yourself? See [installing from a release or from source](docs/usage.md#install).

## How it works

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/images/how-it-works-dark.webp">
    <img src="docs/images/how-it-works-light.webp" alt="A right-click, copy or selection event goes from window to document to the element. Let's Copy listens on window in the capture phase and stops it there, so the page's blocker on document and the inline handler on the element never run and the browser does its default.">
  </picture>
</p>

Let's Copy hears the event before the page does and stops the page's blocker from running, so the browser
does what it normally would. The [details](docs/how-it-works.md) cover CSS blockers and the limits.

## Documentation

| Page | What's in it |
|---|---|
| [Install and use](docs/usage.md) | Every way to install it, each switch in the popup |
| [How it works](docs/how-it-works.md) | What gets unblocked and how, good to know, permissions, privacy |
| [Development](docs/development.md) | Tests, demo page, packaging and releases |

## License

[MIT](LICENSE). The toolbar icons are from Flaticon (below) and come under Flaticon's own license.

## Icon credits

- Enable: <https://www.flaticon.com/free-icon/check_9902393?related_id=9902393&origin=pack>
- Disable: <https://www.flaticon.com/free-icon/copy_9902369?term=copy&page=1&position=13&origin=search&related_id=9902369>
