# Nopelist

> chrome extension that blocks the sites u waste time on

just paste a link and its blocked. thats literally it.

u can also make a schedule, lock urself in when exams are coming up, and see how many times u tried to sneak back in lol.

no accounts, no tracking, everything stays in ur browser's local storage.

made by [Gaurab Pantha](https://gaurabdev.com)



## what it does

- **paste any link.** `youtube.com`, a full `https://` link, `*.reddit.com`, `localhost`, or even an IP address. it cleans up the link automatically so u don't have to worry about formatting.
- **block a whole website or just a part of it.** block an entire domain or use a specific URL pattern to block only certain pages.
- **schedules.** choose when websites should be blocked, like during school hours or on weekdays. overnight schedules work too, for example `22:00` to `06:00`.
- **lock in mode.** choose `30 min`, `1h`, `2h` or `4h`. while the timer is running, u can't disable blocking, pause it or delete sites from inside the extension.
- **storage protection.** if u try changing the extension's storage through devtools during a lock, the background script restores the locked settings.
- **temporary pause.** sometimes u actually need a blocked website. the block page has an "i really need it" button. wait 10 seconds and blocking pauses for 5 minutes before opening the page.
- **slip counter.** keeps track of how many times u tried visiting blocked sites. there's also a 7 day chart and a list of the sites u try opening the most.
- **quick blocking.** use the popup, right click on a page or link, or press `Alt+Shift+B` to block a website.
- **bulk add and export.** add multiple websites together, export ur blocklist and set a custom message for the block page.
- **already open tabs.** tabs that are already open get redirected when u add a website to the blocklist.
- **themes.** light mode is enabled by default. u can switch to dark mode using the sun/moon button, and it remembers ur choice.



## how to install

nopelist isn't available on the chrome web store yet, so u need to install it manually.

1. download or clone this repository.
2. open chrome and go to `chrome://extensions`.
3. enable Developer mode from the top right corner.
4. click on Load unpacked.
5. select the `nopelist` folder.
6. pin the extension to ur toolbar.

thats it, ur ready to use it.



## project structure

```text
nopelist/
├── manifest.json     # extension settings and permissions
├── background.js     # blocking engine, schedules and lock timers
├── common.js         # shared functions and schedule calculations
├── ui.js             # UI drawing helpers
├── theme.js          # light and dark mode setup
├── popup.html        # extension popup layout
├── popup.js          # popup actions and event handlers
├── options.html      # settings and statistics dashboard
├── options.js        # settings, locks and stats logic
├── blocked.html      # page shown when a website is blocked
├── blocked.js        # handles the temporary pause countdown
├── base.css          # shared styles and theme colors
└── fonts/            # locally stored Inter font files
```

---

## how it works

nopelist uses chrome's `declarativeNetRequest` API to block websites.

when u add a website, the extension creates a redirect rule. whenever u try opening that website, chrome redirects u to the extension's own `blocked.html` page.

the original URL is passed along so the extension knows which website u were trying to visit.

it doesn't read the content of ur pages or messages. the blocking system works through URL matching and redirects.

everything is stored locally in ur browser. there's no account system or external server needed.

check [PRIVACY.md](./PRIVACY.md) for more information.

---

## limitations

there are a few things that nopelist can't do because of how chrome works.

- **single page websites:** websites like youtube can change pages without reloading. sometimes the blocking page will only appear after refreshing or opening a new tab.
- **chrome internal pages:** URLs like `chrome://settings` can't be blocked by extensions.
- **lock mode:** lock mode prevents changing settings inside nopelist while the timer is active. it also restores protected storage if someone tries to modify it through devtools. however, chrome still allows users to disable or uninstall extensions from `chrome://extensions`. extensions can't completely prevent that.

---

## permissions

| permission | why it's needed |
|---|---|
| `storage` | saves blocked sites, schedules, settings and statistics locally. |
| `alarms` | handles schedules, lock timers and temporary pauses. |
| `declarativeNetRequest` | redirects blocked websites to the block page. |
| `contextMenus` | adds the block option to the right click menu. |
| access to all sites | allows blocking rules to work across websites and handles tabs that are already open. |

---

## credits

- **Inter:** [Inter font](https://github.com/rsms/inter) by The Inter Project Authors.
- **License:** SIL Open Font License 1.1.

---

made by [Gaurab Pantha](https://gaurabdev.com)
