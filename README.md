# Nopelist 🚫

> chrome extension that blocks the sites u waste time on

just paste a link and its blocked. thats literally it. u can also make a schedule, lock urself in when u got exams coming up, and see how many times u tried to sneak back in lol. no accounts, no tracking, everything stays in ur browser local storage.

made by [Gaurab Pantha](https://gaurabdev.com)

---

## ✨ what it even do

- **paste anything.** `youtube.com`, a whole `https://` link, `*.reddit.com`, `localhost`, or even an IP address. it cleans it up for u automatically so u dont gotta type it all perfect or whatever.
- **block a whole site or just one part.** `youtube.com` blocks everything on there, `://://youtube.com` blocks only shorts so u can still watch normal vids.
- **schedule.** only block at certain times, like during school hours or weekdays. overnight works too (like `22:00` to `06:00`).
- **lock me in.** pick `30 min`, `1h`, `2h` or `4h`. until the timer runs out u cant turn blocking off, pause it, or delete a site. if u try to mess with the extensions storage data in devtools it just gets undone automatically by the background script lol.
- **pause for 5 min, 15 min or 1 hour.** on the block page there is an *"i really need it"* button, but u have to wait through a 10 seconds countdown first (u can still back out). after that it pauses for 5 mins and takes u to the page.
- **slip counter.** tally marks for every site u tried to open, a 7 day chart, and ur top sites u keep trying to sneak into.
- **quick ways to block.** hit *"block this site"* in the popup menu, right click on any page or link, or press `Alt+Shift+B` shortcut to toggle blocking super fast.
- **bulk add, export ur list, and write ur own custom block page message.**
- **tabs u already got open get blocked right away when u add the site.**
- **light mode by default, dark mode with the sun/moon button.** it remembers what u picked.

---

## 🚀 how to install (since its not on web store yet)

1. download or clone this repo
2. open chrome and go to `chrome://extensions`
3. turn on **Developer mode** in the top right corner
4. click **Load unpacked** and select the `nopelist` folder
5. pin it to ur toolbar and ur good to go

---

## 📁 files and code structure

```text
nopelist/
├── manifest.json     # extension settings (Manifest V3 metadata stuff)
├── background.js     # the main blocking engine, schedule checks, lock timers, and shortcut handlers
├── common.js         # link cleanup functions and schedule math stuff that every page uses
├── ui.js             # small drawing helpers (site stickers, tally marks, layout renderers)
├── theme.js          # sets light/dark mode before the page loads so u dont get flashbanged
├── popup.html        # the popup window layout u see when clicking the icon
├── popup.js          # popup click triggers and button listeners
├── options.html      # advanced dashboard settings page layout
├── options.js        # settings logic, lock managers, and stats math
├── blocked.html      # the custom page u see instead of the distracting website
├── blocked.js        # countdown handler for the delay pause button logic
├── base.css          # shared stylesheet styles and both theme colors
└── fonts/            # Inter font folder, cut down to just the letters used
```

---

## ⚙️ how it works inside

for every site on ur custom list, `background.js` registers a chrome `declarativeNetRequest` rule that redirects the page to `blocked.html` and passes along the original link u were trying to open. it never reads whats inside ur text pages or messages at all. u can read more inside [`PRIVACY.md`](./PRIVACY.md).

---

## 🤷‍♂️ things it cant do (limitations)

- **sites that change pages without reloading** (like how youtube updates the page without refreshing) only show the block page after u hit reload or open a new tab.
- `chrome://` internal pages cant be blocked cuz google engine security doesnt allow extensions to touch them.
- lock in mode stops everything inside Nopelist settings, but u can still disable or completely uninstall the extension from `chrome://extensions`. i cant stop that with code, thats just a built in chrome safety thing for users.

---

## 🔒 permissions u gotta give

| permission | why it needs it |
| :--- | :--- |
| `storage` | saves ur block lists, custom schedules and slip stats safely on ur own device. |
| `alarms` | turns the schedule on and off, ends temporary pauses and clears locks on time. |
| `declarativeNetRequest` | sends distracting sites to the block page interceptor. |
| `contextMenus` | the right click mouse "Block this site" quick button. |
| `access to all sites` | chrome framework needs this for running redirects, and to instantly move tabs u already got open. |

---

## 🙏 credits

- **font:** [Inter](https://github.com) by The Inter Project Authors, SIL Open Font License 1.1
