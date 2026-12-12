# Mono, a distraction-free YouTube extension

![Mono](art/splash_1280_800.png)

## What it removes

### Header
- Hamburger menu and left sidebar
- Notification bell
- Create button

### Watch page

![Watch page](art/ss1_1280_800.png)

- Right-hand recommendations sidebar
- End-of-video recommendation grid
- End cards overlaid on the video
- Subscribe button
- Download, Save, and More (...) buttons
- Comment input box
- Comment reply and engagement bars
- Info cards under the description
- Live chat replay header
- "Up next" carousel in live chat sidebars

### Search page

![Search page](art/ss4_1280_800.png)

- Shelf recommendations
- Shorts shelves
- Individual Shorts results
- Horizontal card shelves
- Channel cards
- Channel image and name links
- Shorts and channel search filter chips
- Collapsed sidebar

### Comments

![Comments](art/ss2_1280_800.png)

- Comment input box
- Reply and engagement bars
- Creator reply indicators

## What it keeps

Everything you actually need: the search bar, the video player, comments (read-only), the description, the playlist panel when you're watching a playlist, and your account controls.

### Themes

![Night mode](art/ss3_1280_800.png)

And yes, night mode is still here.

## Installation

| Product | Link |
| --- | --- |
| 🌐 Mono for YouTube (Chrome) | [Install from the Chrome Web Store](https://chromewebstore.google.com/detail/focus-for-youtube/nppiofogichmlkadpbpkpojpidedifeh) |
| 🦊 Mono for YouTube (Firefox) | [Install from Firefox Add-ons](https://addons.mozilla.org/en-US/firefox/addon/mono-extension/) |

## Design principles

- **CSS-only** - YouTube cleanup is handled entirely by CSS
- **No feature creep** - if it doesn't reduce distraction, it's not included
- **Minimal footprint** - one stylesheet, one manifest, and one icon
- **Non-destructive** - hides elements visually, does not modify the DOM

## Known limitations

- YouTube frequently updates its internal class names and element structure. If something stops working, the relevant selector likely needs updating.
- Some elements use YouTube's custom web components (e.g. `ytd-*`) which may behave differently across page navigations due to YouTube's single-page app architecture.
- The watch page centering (`#primary` offsets) is tuned for typical desktop widths and may need adjustment on very large or ultrawide screens.