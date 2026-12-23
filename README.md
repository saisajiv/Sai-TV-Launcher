# Sai TV Launcher

A TV home screen for Sai — inspired by modern Android TV launchers (original design, no copied logos or assets).

Live: https://saisajiv.github.io/Sai-TV-Launcher/

## Use it like a TV
- **Arrow keys** move the glowing focus, **Enter** opens, **Esc** goes back, **F** pins/unpins a favourite.
- Mouse, touch and gamepad (D-pad + A/B) work too.
- Best in fullscreen on a TV browser, laptop or tablet. Settings → Fullscreen.

## What's inside
- Rotating featured hero, Favourite Apps, Continue Watching demo cards, Streaming, Games, Music & Radio, and My Apps (Sai's own apps).
- Streaming tiles open that service's website — sign in there with your own account.
- Search, all-apps grid, add your own app tiles (saved on device), remove them anytime.
- 3 profiles, each with its own favourites; edit name/colour in Settings.
- Wallpaper themes: Aurora, Midnight, Sunset, Forest, Purple Black. Compact rows, 12/24-hour clock, ambient screensaver after 60s idle.

Everything saves in the browser on this device only.

## Liquid Glass + Store + keyboard update
- **Everything Liquid Glass** — aurora background, frosted translucent top bar, hero, tiles, sheets, keyboard and store cards with blur, specular borders and a glass focus glow. Wallpaper themes tint the glass.
- **🛍 Sai Store** — buy extra apps (Khan Academy, Duolingo, NASA, Chess.com, Sketchpad and more) with **Sai Coins 🪙 — free virtual coins, no real money ever**. Start with 500, claim a +100 daily bonus, earn +5 when you open an app (up to +50/day). Installed apps land in the "Installed from Store" row; uninstall refunds half the price. Balance shows in the top bar and the Store.
- **Custom keyboard** — glass on-screen QWERTY keyboard for Search, Store search, Add App, profile name and rename: numbers/symbols (?123), Shift/CAPS, Space, ⌫, Clear, Done. Fully D-pad navigable (arrows + Enter), tap/click works, and a real keyboard still types.
- **Change any app's icon** — right-click a tile (or press **I** while moving it) to open Edit: pick an emoji icon, tile colour, rename it, pin/unpin, reset, or remove/uninstall custom and Store apps. Changes show everywhere.
- **Long-press to change order** — hold a tile (mouse/touch), hold **Enter**, or press **E**: tiles jiggle, arrows move the selected app left/right and between rows, or drag it. **Enter/Done** saves the order, **Esc** cancels. Favourites move left/right only.

Coins, installed apps, icon changes and row order save in the browser on this device only (`saiTV.coins`, `saiTV.installed`, `saiTV.iconOverrides`, `saiTV.order`).

## Liquid Glass v3 + Google TV 16-style update
- **More liquid, more transparent** — tiles/panels are now much clearer glass: stronger blur + saturation + brightness, refraction-style edge highlights, specular streaks, aurora colours showing through, and a shine sweep across the focused tile. Labels sit on dark glass chips so text stays readable.
- **Icon themes** — 🌈 Colorful, ⚫ Dark, ⚪ Light, 💎 Clear. Pick in Settings or Quick Settings (**Q**); applies to all tiles, Store icons and profile avatars, saved as `saiTV.iconTheme`. Per-app icon/colour overrides still work (colour shows in Colorful; glyph/name changes show in every theme).
- **No instruction bar** — the bottom hint pill is gone. **Top bar no longer sticks** — it sits at the top and scrolls away; arrowing up to it scrolls back.
- **First-time tutorial** — 6-step glass tour on first visit (remote keys, reorder/icon edit, Store coins, voice/search, themes). Next/Back/Skip, dots, D-pad friendly; never shows again after finish/skip. Replay in Settings or Quick Settings.
- **Voice search** 🎤 — Web Speech API where available (Chrome/Edge): say "open YouTube", "search chess", "open store", "quick settings", "ambient". Falls back to the glass keyboard. Key **V**.
- **📺 Live TV row** — YouTube Live, Pluto TV, Tubi, Plex Live, Samsung TV Plus, PBS Kids Live (each opens that site; availability varies by country). Live tab in the top bar jumps to the row.
- **✨ For You** recommendations from your favourites/recent categories, **🔖 Watchlist** (press **W** on any app, or Edit → Watchlist), and **Continue Watching** now tracks your recently opened apps (demo cards only until you open something).
- **🧒 Kids mode** — kid-safe apps only, bigger tiles, no PIN. **▦ App-only mode** — simple grid only.
- **⚡ Quick Settings (Q)** — Wi-Fi/Bluetooth display toggles (visual only, labelled), brightness dimming slider, launcher volume slider (doesn't change TV volume), Ambient mode, screensaver, fullscreen, tutorial, Kids/Energy toggles, icon themes. Arrow keys adjust sliders when focused.
- **🌅 Ambient Mode** — photo-frame gradient scenes cycling with big clock, date and tip cards (no fake weather). Any key/tap exits.
- **🏠 Smart Home** — links to SaiCams/Home Hub/RadioWave plus clearly-labelled demo switches (local only).
- **🔔 Notifications** — locally generated (daily bonus, store picks, tutorial, watchlist), bell dot in top bar, clear-all for the day.
- **📡 Cast help** — honest steps for Chrome Cast tab, TV browser bookmark, and iPhone Screen Mirroring (a web page can't cast itself).
- **Accessibility & energy** — larger text, reduce motion, high-contrast yellow focus ring, energy saver (dims + stops aurora).

New keys: **Q** quick settings · **W** watchlist · **V** voice. New storage: `saiTV.tutorialDone`, `saiTV.watchlist`, `saiTV.recent`, `saiTV.smartDemo`, `saiTV.notifCleared`, extra fields in `saiTV.settings`.
