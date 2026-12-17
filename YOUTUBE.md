# Watch page
> 17 December 2026

```
ytd-watch-flexy
├─ #full-bleed-container
│  └─ #player-full-bleed-container   player moves here in fullscreen
└─ #columns
   ├─ #primary > #primary-inner
   │  ├─ #player > … > #player-container-inner   player lives here normally
   │  └─ #below   title, description, comments
   └─ #secondary > #secondary-inner   #panels, #playlist, #related, …
```

- `#full-bleed-container` sits above `#columns` and is empty (0px tall) in the normal view.
- The header is fixed, 56px tall, and covers the top of the page.
- At 1002px wide and up, `ytd-watch-flexy` has `is-two-columns_`.

## Fullscreen

YouTube makes the whole page fullscreen (`<html>`), not just the video. It then uses CSS to make it look like only the video is showing.

When fullscreen starts:

- `ytd-watch-flexy` gains `fullscreen` and `full-bleed-player`, and loses `default-layout`. `is-two-columns_` stays if the screen is 1002px wide or more. `theater` isn't added.
- `ytd-app` gains `fullscreen`, `masthead-hidden` and `scrolling`.
- The player moves into `#player-full-bleed-container`, which fills the screen.
- Everything else is hidden by `ytd-watch-flexy[fullscreen] #columns { display: none }` (not `!important`). This leaves the page exactly one screen tall, so it can't scroll, and any earlier scroll position snaps back to the top.
- About 170ms and 300ms later, YouTube calls `focus()` on `#movie_player`. Depending on timing, this can scroll the player into view.

In fullscreen, the mouse wheel doesn't scroll the page. It scrolls a "More videos" grid inside the player (`.ytp-fullscreen-grid`). While it does, the player gets `ytp-fullscreen-grid-active` and `ytp-grid-scrolling`, and the controls bar (`.ytp-chrome-bottom`) slides up and fades out. Comments never show in fullscreen.

## What this means for styles.css

- Rules that depend on `[is-two-columns_]` or `:not([theater])` still apply in fullscreen. Add `:not([fullscreen])` where they shouldn't.
- An `!important` `display` on `#columns` beats YouTube's fullscreen hide rule. The page then stays scrollable, and an earlier scroll position carries into fullscreen.
- Hiding `.ytp-fullscreen-grid-main-content` empties the grid, but the wheel still opens it. CSS can't stop the wheel.

## Testing tips

These notes were checked in headless Edge, with and without the extension. Headless needs two things for fullscreen to work: the fullscreen permission granted, and a large screen (`--screen-info={1920x1080}`). Otherwise the default 800×600 screen drops YouTube to one column.
