[Back to the README](../README.md)

# How it works

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="images/how-it-works-dark.webp">
    <img src="images/how-it-works-light.webp" alt="A right-click, copy or selection event goes from window to document to the element. Let's Copy listens on window in the capture phase and stops it there, so the page's blocker on document and the inline handler on the element never run and the browser does its default.">
  </picture>
</p>

Sites block copying in a handful of ways. They set `user-select: none` in CSS, put
`oncopy="return false"` on elements, or listen for `contextmenu`, `copy` or `selectstart` and cancel
them. Let's Copy deals with all three ([`src/enable.js`](../src/enable.js)):

1. For every site you turn on, the service worker ([`src/background.js`](../src/background.js)) registers
   a content script that runs at `document_start` in the page's own JavaScript world. That is before
   any of the page's scripts.
2. The script listens for `contextmenu`, `selectstart`, `copy`, `cut`, `paste`, `dragstart` (and the
   right mouse button) on `window`, in the capture phase. That is the first stop of every event, so it
   can stop the event before any of the page's listeners see it. The browser then does what it
   normally does: shows the menu, copies the text, starts the selection. On sites where you switch on
   *Unblock Ctrl+C / ⌘C*, the copy shortcut's `keydown` is one more event on that list.
3. It adds a stylesheet that sets `user-select: auto !important` on everything. It also removes inline
   blockers (`oncontextmenu`, `oncopy`, `onselectstart`, `onmousedown`, `unselectable`, …), including on
   elements the page adds later.

On csdn.net it also switches on `designMode`, which makes CSDN's code blocks selectable.

### Good to know

- **The page's own copy and paste handling is skipped too.** While a site is on, its `copy`, `cut` and
  `paste` listeners never run, including useful ones such as pasting an image into a chat box. If a web
  app misbehaves, turn Let's Copy off for that site, or turn off Always on.
- **Ctrl+C blocked on the keyboard needs the extra switch.** Some sites cancel the `Ctrl+C` key press
  itself. Switch on *Unblock Ctrl+C / ⌘C* for those sites, or use **Copy** from the right-click menu.
  While the switch is on, the site's own Ctrl+C handling doesn't run either.
- **Turning a site off reloads it.** The unlock can't be undone in a page that's already open.

## Permissions

| Permission | What it is for |
|---|---|
| `storage` | Remembers the sites you turned on, where Ctrl+C is unblocked, and whether Always on is set, in your browser profile. |
| `scripting` | Runs the unlock script on the sites you turned on. |
| Access to all websites (`<all_urls>`) | Lets the unlock script run on whichever site you pick, and lets the popup show which site the current tab is on. |

Let's Copy only runs its script on sites in your list, or on every site while Always on is set.

## Privacy

Nothing leaves your browser. Let's Copy has no analytics and no server, and it keeps its two settings
in `chrome.storage.local` on your computer. The only thing the popup loads is the current tab's own
icon, from the address your browser already found for it (usually straight from the cache). The full
policy is in [PRIVACY.md](../PRIVACY.md).
