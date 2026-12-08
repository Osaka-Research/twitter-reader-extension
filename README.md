# Twitter Reader & Auto-Scroller

**Hands-free Chrome extension that auto-scrolls your Twitter/X timeline and reads tweets aloud using the browser's built-in Web Speech API — zero API keys, zero build step, 100% local.**

[![Manifest V3](https://img.shields.io/badge/Manifest-V3-4285F4?logo=googlechrome&logoColor=white)](manifest.json)
[![Vanilla JavaScript](https://img.shields.io/badge/JavaScript-Zero%20Dependencies-F7DF1E?logo=javascript&logoColor=black)](content.js)
[![GitHub stars](https://img.shields.io/github/stars/Osaka-Research/twitter-reader-extension?style=flat)](https://github.com/Osaka-Research/twitter-reader-extension/stargazers)
[![Last commit](https://img.shields.io/github/last-commit/Osaka-Research/twitter-reader-extension)](https://github.com/Osaka-Research/twitter-reader-extension/commits/main)

[Quick Start](#quick-start) · [Features](#features) · [How It Works](#how-it-works) · [Controls & Reference](#controls--reference)

```mermaid
flowchart LR
    A["X / Twitter Tab"] --> B["content.js (Shadow DOM Panel)"]
    B --> C["Auto-Scroller (16ms loop, 1–20 px/tick)"]
    B --> D["DOM Extractor ([data-testid='tweet'])"]
    D --> E["Web Speech API (speechSynthesis, 0.5x–2.0x)"]
    E -->|"End of loaded feed"| F["Scroll +600px & Load More"]
    F --> D
```

---

## Why This Exists

Long threads and fast-moving timelines require constant scrolling and screen focus. Instead of paying for third-party TTS SaaS tools or handing feed data to external APIs, this extension injects a lightweight floating panel directly onto `x.com` and `twitter.com` and runs completely inside your browser.

| Capability | Manual Browsing / Cloud TTS | Twitter Reader & Auto-Scroller |
| :--- | :--- | :--- |
| **API Keys & Accounts** | Often requires paid TTS keys | **None** — uses native `window.speechSynthesis` |
| **Data Privacy** | Tweet text sent to remote servers | **100% on-device** in the active tab |
| **UI Isolation** | Popups close when you click away | **Draggable Shadow DOM** panel stays on-page |
| **Setup** | Build toolchains or sign-ups | **Load unpacked** in `chrome://extensions` |

---

## Features

- **Isolated Floating Control Panel (`𝕏 Reader`)**: Injects a `260px` dark-mode Shadow DOM overlay (`#twr-host`) onto `twitter.com` and `x.com` that you can drag anywhere, minimise (`─`), or close (`✕`) without affecting page styles.
- **Variable-Speed Auto-Scroll**: Smooth `16ms` interval scrolling with a live speed slider (`1`–`20` px/tick, default `3`), a one-click **↑ Top** jump, and automatic stop when reaching the bottom of the page.
- **Continuous Text-to-Speech Reading**: Extracts tweet author and body text from `[data-testid="tweet"]` elements, speaks `"Tweet by <author>. <text>"` at `0.5×`–`2.0×` speed (default `1.1×`), highlights the active tweet with a `#1d9bf0` outline, and centers it in view.
- **Infinite-Feed Continuation**: When speech reaches the last loaded tweet, the extension scrolls down `600px`, waits `2000ms` for new tweets to render, and keeps reading automatically.
- **Live Timeline Status**: Displays current state (`Idle`, `Scrolling`, `Reading`, or `Scrolling + Reading`) alongside a live visible tweet counter updated every `2` seconds.
- **Popup Recovery & Update Checks**: Click the toolbar icon (**Show Overlay**) to re-mount a closed overlay, while `background.js` checks `manifest.json` against GitHub for newer releases.

---

## Quick Start

Works on Chrome, Edge, Brave, and other Chromium-based browsers with zero build steps.

1. **Clone the repository** (or extract `twitter-reader-extension.zip`):
   ```bash
   git clone https://github.com/Osaka-Research/twitter-reader-extension.git
   ```
2. **Load into Chrome**:
   - Open `chrome://extensions`
   - Enable **Developer mode** (top-right toggle)
   - Click **Load unpacked** and select the `twitter-reader-extension` folder
3. **Start reading**:
   - Open [x.com](https://x.com) or [twitter.com](https://twitter.com)
   - The **𝕏 Reader** panel appears in the top-right corner (`top: 80px; right: 16px`)
   - Click **▶ Scroll** to auto-scroll, **🔊 Read** to listen to tweets, or run both together

> **Note:** If you close the floating panel with `✕`, click the extension icon in your browser toolbar and press **Show Overlay** to bring it back.

---

## How It Works

1. **Content Injection (`manifest.json` → `content.js`)**: At `document_idle` on `https://twitter.com/*` and `https://x.com/*`, `content.js` mounts an open Shadow DOM (`#twr-host`) so X/Twitter's CSS never breaks the panel layout.
2. **Tweet Parsing (`extractTweets`)**: Queries `[data-testid="tweet"]` nodes, reading `[data-testid="User-Name"]` for the author name and `[data-testid="tweetText"]` for the post body, skipping media-only posts with no text.
3. **Speech Queue (`speakNext`)**: Wraps each tweet in a `SpeechSynthesisUtterance`, highlights the active element, scrolls it into the center of the viewport, and advances on `onend` / `onerror`.
4. **Update Service Worker (`background.js`)**: Compares the local `manifest.json` version with `main/manifest.json` on install/startup and displays a clickable browser notification when a newer version is available.

### Project Structure

```text
twitter-reader-extension/
├── manifest.json                 # Manifest V3 config, permissions, and host rules
├── content.js                    # Floating Shadow DOM UI, auto-scroller, and Web Speech TTS
├── content.css                   # Highlight & toast styles
├── popup.html / popup.js         # Toolbar popup to toggle the floating overlay
├── background.js                 # Service worker for version update notifications
├── updates.xml                   # Chrome CRX auto-update manifest
├── icons/                        # Extension icons (16px, 48px, 128px)
└── .github/workflows/release.yml # CI workflow to pack & publish signed .crx releases
```

---

## Controls & Reference

### Floating Panel Controls

| Control | Range / Action | Default | Description |
| :--- | :--- | :--- | :--- |
| **Speed** | `1` – `20` | `3` | Pixels scrolled per `16ms` tick (`window.scrollBy`) |
| **↑ Top** | Button | — | Smooth-scrolls back to the top of the timeline |
| **▶ Scroll / ⏹ Stop** | Toggle | Off | Starts or stops continuous auto-scrolling |
| **Rate** | `0.5×` – `2.0×` (`5`–`20`) | `1.1×` | `SpeechSynthesisUtterance.rate` applied when reading starts |
| **🔊 Read / ⏹ Stop** | Toggle | Off | Starts or stops sequential tweet narration & highlighting |
| **─ / ✕** | Titlebar buttons | Expanded | Minimises the panel body or removes the overlay from the page |

### Internal Message Actions (`chrome.runtime.onMessage`)

`content.js` also exposes a message bridge used by `popup.js`:

| Action | Payload | Behaviour |
| :--- | :--- | :--- |
| `TOGGLE_OVERLAY` | — | Mounts or removes `#twr-host` on the active Twitter/X tab |
| `START_SCROLL` | `{ speed?: number }` | Sets scroll speed and starts auto-scrolling |
| `STOP_SCROLL` | — | Stops auto-scrolling |
| `START_READ` | `{ rate?: number }` | Starts reading visible tweets aloud at the given rate |
| `STOP_READ` | — | Cancels `window.speechSynthesis` and clears tweet outlines |
| `SCROLL_TO_TOP` | — | Smooth-scrolls window to `y = 0` |
| `GET_STATUS` | — | Replies with `{ scrolling, reading, scrollSpeed }` |

### Manifest Permissions

| Permission | Purpose |
| :--- | :--- |
| `activeTab`, `scripting` | Communicate with the active `twitter.com` / `x.com` tab from the toolbar popup |
| `storage` | Declared for extension state persistence |
| `notifications` | Show update notifications from `background.js` when a new version is released |
| `host_permissions` | Scoped strictly to `https://twitter.com/*` and `https://x.com/*` |

---

If this extension makes catching up on timelines easier, consider giving the repo a star so others can discover it.
