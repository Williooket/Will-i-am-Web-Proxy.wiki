## Update Log 1: The First Version
*v1.0*

The beginning of Will i am proxy.

- A fast web proxy server built with Fastify
- Ultraviolet as the proxy engine, with Wisp handling connections
- A simple home page with a search bar that accepts web addresses or searches
- Quick links to popular sites
- Back, forward, reload and fullscreen buttons
- Brotli/gzip compression and long-term caching to keep pages fast
- Light and dark mode that follows your device

---

## Update Log 2: Settings
*v1.1*

- **New:** a Settings menu
- **New:** choose your search engine: DuckDuckGo or Brave
- **New:** pick your own theme colour
- **New:** change the name the browser tab shows
- **New:** about:blank mode
- **Fixed:** the Go button did nothing. The page was waiting forever for the background helper (the service worker) to start. It now shows "Connecting…" and a clear error if something goes wrong.

---

## Update Log 3: First Redesign
*v1.2*

- **New:** a complete redesign with glass panels, a glowing animated background and smooth animations
- **New:** the first Will i am proxy logo (the globe and shield)
- **New:** a connection status pill on the home page
- **New:** a loading bar while pages load
- **New:** light and dark mode switch in Settings
- **New:** keyboard shortcut: press `/` to jump to the search bar

---

## Update Log 4: Connection Fixes
*v1.3*

- **Changed:** moved from the old, discontinued wisp-server-node to the newer wisp-js, which fixed the server crashing on start
- **New:** libcurl connection added alongside Epoxy
- **Fixed:** "headers is not iterable" errors on every site, caused by mismatched package versions
- **Fixed:** missing server files after uploading through GitHub's website

---

## Update Log 5: Tabs and Tools
*v1.4*

- **New:** multiple tabs. `Alt + T` for a new tab, `Alt + W` to close one, `Alt + 1–9` to switch
- **New:** switch between libcurl and Epoxy connections, from Settings or the badge in the top bar
- **New:** shortcuts. Click the star to save any page, and add or remove shortcuts on the home page
- **New:** history, with "Recently visited" on the home page and address bar suggestions
- **New:** "Try again" button when a page fails to load
- **New:** Clear history and Reset everything options
- **Fixed:** removed a security header that stopped some pages from loading inside the proxy
- **New:** one-file update script to install updates easily

---

## Update Log 6: The Secret
*v1.5*

- **New:** click the logo on the home page to reveal a secret picture 👀
- **New:** a "Back to menu" button, plus `Esc` or clicking outside to close it

---

## Update Log 7: Dashboard 2.0 and Public Chat
*v1.6*

- **New:** redesigned dashboard with a side bar, a big clock and greeting, and a spinning ring around the logo
- **New:** search engine switch built into the search bar
- **New:** Public chat 💬
  - Talk with everyone using the proxy, live
  - Send pictures, screenshots, or photos from your camera
  - Paste images with `Ctrl + V` or drag them in
  - Pictures from others stay blurred until you tap them
  - Unread message badge and "people online" counter
  - Pick your own chat name
  - Spam protection
  - Moderator tools: delete messages, ban people and clear the chat with a private moderator key
- **New:** backup mode so chat keeps working on networks that block live connections
- **New:** keyboard shortcut: `Alt + C` opens the chat
- **Fixed:** people on the same Wi-Fi were blocking each other's messages through the spam limit
- **Fixed:** the bookmark star lost its icon

---

## Update Log 8: Scramjet 2 🚀
*v2.0*

The biggest update yet.

- **New:** Scramjet 2, the newest proxy engine. YouTube, games and modern sites now work.
- **New:** Ultraviolet kept as a backup engine. If Scramjet can't start, the proxy switches automatically.
- **New:** sign-in pop-ups and "open in new tab" links now stay inside the proxy, and logins are kept
- **New:** Games section 🎮
  - 25 games opening from their official sites, including Super Liquid Soccer
  - Search, categories, and "Add a game" for your own favourites
- **New:** Verity AI ✨
  - Chat with Claude, ChatGPT or Gemini from one page
  - Black page with big yellow rain
  - Answers type out live, with a Stop button and Copy button
  - Usage limits so nobody can overuse it
- **New:** a brand-new dashboard with widgets for Verity AI, featured games and live chat
- **New:** a full Settings page, with backup and restore of your settings
- **New:** open tabs are remembered if you reload
- **New:** shortcuts: `Alt + H` home, `Alt + G` games, `Alt + A` Verity AI
- **Fixed:** chat showed "Just you online" and messages didn't reach others. Chat now uses a stronger live connection, with a check every few seconds as backup.

---

## Update Log 9: Palm Tree 🌴
*v2.1*

- **New:** the palm tree and sunset logo
- **New:** a simpler, cleaner design based on the logo: white, navy and orange
- **New:** everything is bigger and easier to read
- **New:** hide or show the sidebar with one button, or `Alt + S`
- **New:** Google and Bing search added, alongside DuckDuckGo and Brave
- **Changed:** the logo sits on a white badge in dark mode so it stays visible
- **Changed:** transparent logo background in light mode

---

## Update Log 10: Clean Release
*v2.2*

- **Changed:** rewritten README with a simple step-by-step guide for running it on your own computer or a server
- **New:** "Use it responsibly" section in the README
- **New:** Blank tab mode in Settings, which opens the proxy in an about:blank tab
- **Removed:** tab disguise and panic key
- **Removed:** link to an unlicensed games pack (all official games stay)
- **Fixed:** installs now work on every setup thanks to `--legacy-peer-deps`
- **Fixed:** a missing-files problem caused by GitHub's upload page skipping folders

---

## Update Log 11: Verity Always On
*v2.3*

- **New:** Auto mode for Verity AI, which uses whichever AI is set up and working
- **New:** if one AI fails, Verity switches to another one by itself
- **New:** busy models are retried, then Verity moves to lighter backup models from the same AI
- **New:** each answer shows which AI replied
- **New:** API keys can be stored as Codespaces secrets, so they never need re-entering
- **Changed:** clear, friendly message when every AI is busy

---

## Update Log 12: Dark Mode, Names and Quick Exit 🌙
*v2.4*

- **New:** a darker dashboard, now the default
  - Almost-black background with a soft orange sunset glow
  - The logo glows and the title has a white shine
  - The search bar, shortcuts and cards are darker and lift slightly when you hover over them
  - Light mode is still one click away in Settings
- **New:** big live clock on the home page
  - Ticks every second, with the seconds in orange
  - Shows the greeting and the date underneath
  - Pick 24-hour or 12-hour in Settings
- **New:** give the proxy your own name in Settings
  - Shows in the sidebar, on the home page and on the browser tab
  - Blank tab mode shows your name and the palm tree logo instead of "about:blank"
  - "Use the original name" sets it back
- **New:** quick exit key
  - Press **`** (the key above Tab) anywhere, even inside a website or game, to leave the proxy straight away
  - Choose your own key and where it takes you in Settings, or turn it off
  - Pressing Back doesn't bring the proxy back up
- **New:** the P button
  - A small orange P appears at the bottom of the home page when you scroll down
  - Opens Pokémon games as one big full-screen page
  - Links open on the same page, and only "Back to menu" at the top takes you back
- **Fixed:** the proxy lagging or freezing after closing and opening a Chromebook
  - The proxy checks itself when the Chromebook wakes up and reconnects by itself
  - Chat drops dead connections and reconnects straight away
  - The proxy does less work in the background, so the Chromebook doesn't slow down
- **Fixed:** every site showing "Page not found" after the first version of this update

---

## Update Log 13: Faster, Bigger and Simpler ⚡
*v2.5*

- **Fixed:** big lag that could slow down the whole Chromebook
  - After a pause, the proxy kept starting new copies of its connection engine, making lag worse each time. Now it only does a tiny check.
  - Turned off Scramjet's debug extras, which did extra work on every website script
  - The server sends Scramjet's files much faster, and browsers keep them for a day instead of downloading them every time
  - The Verity AI rain uses half as much power and looks almost the same
- **New:** sleeping tabs
  - Tabs left in the background for 5 minutes go to sleep to save memory, and their name fades
  - Click a sleeping tab to wake it up again
  - At most 3 background tabs stay awake at once
- **New:** bigger UI, with larger text, buttons and sidebar
- **New:** the N button next to the P, which opens Neal.fun as one full-screen page
- **Changed:** the P button now opens Classic Game Zone's Pokémon games
- **Changed:** the Games button in the sidebar now opens DuckMath as one full-screen page. Only "Back to menu" takes you back.
- **Changed:** the terminal stays quiet and only shows warnings and errors, instead of a line for every connection
- **Removed:** public chat
- **Removed:** Ultraviolet. Will i am proxy now runs on Scramjet only, and the libcurl/Epoxy connection switch stays in Settings.

---

## Update Log 14: Stay Inside 🛡️
*v2.6*

- **New:** ads, pop-ups and redirects can't take you out of the proxy anymore
  - Websites run in a sandbox: they can do everything they normally do, except open pop-ups or take over your tab
  - Clicking a link that opens a new tab opens it as a tab inside the proxy
  - If a site or ad tries to send your whole tab somewhere else, it opens in a proxy tab instead, with a "Kept you inside the proxy" message
  - Pop-ups that fire without a click (almost always ads) are blocked
  - If a pop-up ever appears outside the proxy, it closes itself straight away
  - Inside the P, N and Games pages, redirects load in that same page
- **New:** adult sites are blocked
  - Blocked on the server, so no ad, pop-up or redirect can get around it
  - Shows a clear "This site is blocked" page instead of a broken one
  - Add more sites under `blockedHosts` in `config.json`
- **New:** SafeSearch is always on for Google, Bing, DuckDuckGo and Brave
- **Tip:** if lots of sites suddenly show "error code 60", switch to Epoxy in Settings → Connection, or run `npm update --legacy-peer-deps` to refresh libcurl
- **Note:** sign-ins that use a pop-up window (like some "Sign in with Google" buttons) won't open. Use the site's normal sign-in page instead.

---

*Will i am proxy is built with Scramjet, Ultraviolet, Wisp and Fastify · AGPL-3.0*
