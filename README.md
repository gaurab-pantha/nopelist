# Nopelist

a chrome extension that blocks the sites u waste time on.

paste a link and its blocked. thats it.

u can also set a schedule, lock urself in when exams are close, and see how many times u tried to sneak back in lol. no accounts, no tracking, everything stays in ur browser.

made by [Gaurab Pantha](https://gaurabdev.com)

## what it can do

paste pretty much anything. `youtube.com`, a full `https://` link, `*.reddit.com`, `localhost`, even an IP address. it cleans the link up for u so don't worry about the format. u can block a whole site or just one part of it with a URL pattern.

schedules let u pick when stuff is blocked, like school hours or weekdays only. overnight ones work too, so `22:00` to `06:00` is fine.

lock in mode is the main thing. pick 30 min, 1h, 2h or 4h, and until the timer ends u can't turn blocking off, pause it, or delete sites from inside the extension. if u try messing with the storage through devtools, the background script just puts the locked settings back.

sometimes u really do need a blocked site, so the block page has an "i really need it" button. wait 10 seconds and blocking pauses for 5 minutes, then it opens the page.

it also counts every time u try to visit a blocked site (the slip counter). there's a 7 day chart and a list of the sites u keep trying to open.

other stuff:
- block from the popup, from the right click menu on a page or link, or with `Alt+Shift+B`
- add a bunch of sites at once, or export ur list
- set ur own message for the block page
- tabs that are already open get redirected when u add a site
- light mode by default, dark mode with the sun/moon button (it remembers)

## install

its not on the chrome web store yet so u gotta load it yourself:

1. download or clone this repo
2. go to `chrome://extensions`
3. turn on Developer mode (top right)
4. click Load unpacked and pick the `nopelist` folder
5. pin it to ur toolbar

## how it works

it uses chrome's `declarativeNetRequest` API. when u add a site, it makes a redirect rule, and when u go to that site chrome sends u to the extension's own `blocked.html` instead. the original URL gets passed along so the page knows what u were trying to open.

it never reads ur pages or messages, its all just URL matching. everything is saved in local storage, no server involved. more in [PRIVACY.md](./PRIVACY.md).

## stuff that doesn't work

- single page sites like youtube can change pages without reloading, so sometimes the block page only shows up after a refresh or a new tab
- `chrome://` pages (like settings) can't be blocked by extensions at all
- lock mode only locks nopelist itself. u can still disable or uninstall the extension from `chrome://extensions` and there's no way around that

## permissions

it asks for `storage` (saving ur sites and stats), `alarms` (schedules, lock timers, pauses), `declarativeNetRequest` (the redirects), `contextMenus` (the right click option), and access to all sites so the rules work everywhere and open tabs can be redirected.

## project files

```text
nopelist/
├── manifest.json
├── background.js   # blocking, schedules, lock timers
├── common.js       # shared helpers
├── ui.js
├── theme.js
├── popup.html / popup.js
├── options.html / options.js   # settings and stats
├── blocked.html / blocked.js   # block page + pause countdown
├── base.css
└── fonts/          # Inter, stored locally
```

font is [Inter](https://github.com/rsms/inter) by The Inter Project Authors, under the SIL Open Font License 1.1.
