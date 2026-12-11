# pomodoro-focus

A simple Pomodoro focus timer with built-in background music. Single `index.html`, no build step.

## Features
- Focus / short break / long break timer (25 / 5 / 15 by default, long break every 4 sessions)
- Chime and optional desktop notification when a session ends
- Daily session and focus-minute count (saved in the browser)
- Themes: Mountain (default, picture background), Sepia, Light, Dark, Ocean, Forest, Auto (follows system) — pick from the ◐ menu next to the title
- Keyboard shortcuts: `Space` start/pause · `R` reset · `S` skip · `M` music on/off · `T` theme

## Music
Generated in the browser, nothing to download:
- Lo-fi beats (drums and vinyl crackle can be toggled)
- Monsoon rain (slow, uneven drips), ocean waves
- Brown noise, pink noise, white noise

Optional tracks: add any of these to a `music/` folder and they appear in the menu automatically:
`music/lofi.mp3`, `music/cafe.mp3`, `music/piano.mp3`, `music/nature.mp3`
(e.g. free tracks from Pixabay Music).

Included tracks (Pixabay Content License), in `music/`:
- Deep focus by atlasaudio — `atlasaudio-deep-focus-586394.mp3`
- Lo-fi focus by zephiramusic — `zephiramusic-lofi-focus-606303.mp3`
- Lo-fi rain by zephiramusic — `zephiramusic-lofi-rain-605327.mp3`

## Deploy on GitHub Pages
Settings → Pages → Deploy from branch → `main` / `(root)` → Save.
The app will be live at `https://imvikv.github.io/pomodoro-focus/`.

Background: snowy mountain illustration from Pixabay (Pixabay Content License), `images/mountain.webp`.
