[Back to the README](../README.md)

# Install and use Let's Copy

## Install

**From the Chrome Web Store:** [Let's Copy](https://chromewebstore.google.com/detail/lets-copy/ggibadcfmilllfefhfbpifbamabehfdd).
Edge can install it from the same page once you turn on *Allow extensions from other stores*.

**From a release:** download `lets-copy-vX.Y.Z.zip` from the
[Releases page](https://github.com/NatLee/lets-copy/releases/latest) and unzip it. Then:

1. Open `chrome://extensions` (or `edge://extensions`) and switch on **Developer mode**.
2. Click **Load unpacked** and pick the unzipped folder.

**From source:** clone the repo and do the same with the `src` folder. After editing a file, press the
reload button on the extension's card.

## Usage

Click the Let's Copy button in the toolbar (pin it from the puzzle-piece menu if you don't see it).

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="images/popup-dark.png">
    <img src="images/popup-light.png" width="340" alt="The Let's Copy popup on blog.example.com: the site switch is on with 'Copy unlocked on this site', a Reload button, the list of what gets unlocked, the Always on switch, and three active sites">
  </picture>
</p>

- **The switch at the top** turns Let's Copy on or off for the site you're on. `Alt+Shift+C` does the
  same without opening the popup. You can change the shortcut at `chrome://extensions/shortcuts`.
  Turning it on works straight away: the toolbar icon changes to a check mark with an **ON** badge,
  and the page shows a short "Let's Copy 已啟用" notice. Turning it off reloads the page, so the site's own rules
  come back.
- **Reload** appears while a site is on. A few sites install their blockers before Let's Copy can get
  in front of them. On those, right-click starts working after one reload, and from then on every
  visit is unlocked from the start.
- **Unblock Ctrl+C / ⌘C** appears while a site is on, and is off by default. Switch it on for sites
  that cancel the copy shortcut itself: the page then never sees Ctrl+C (⌘C on a Mac), so the browser
  copies as usual. It's per site, because web apps with their own Ctrl+C (editors, spreadsheets) need
  to see it. It takes effect straight away, without a reload.
- **Always on** unlocks every site you visit. While it's on, the per-site switch and the shortcut do
  nothing, because there is nothing to switch.
- **Active sites** lists the sites you've turned on. Hover over one and click × to remove it (that
  also forgets its Ctrl+C setting). *Clear all* asks for a second click, then forgets every site and
  every setting, and turns Always on off.
