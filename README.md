# still. — A little space to focus

A responsive, student-friendly dashboard built with HTML, CSS, and vanilla JavaScript. No build step or API keys.

## Run
Open `index.html` in a browser, or serve this folder:

```sh
python3 -m http.server 3000 --bind 0.0.0.0
```

Visit http://localhost:3000. For consistent localStorage behavior, a local server is recommended.

## Features
- Local-time clock, 12/24-hour format, optional seconds, date, and personalized greeting.
- Pomodoro focus and break modes with customizable durations, synthesized soft chimes, completed-session dots, and live tab title.
- Independent stopwatch with pause, resume, reset, and laps.
- Spotify embeds with four study presets and custom playlist, track, album, episode, or show URLs. Paste a valid URL to load immediately.
- Categorized student shortcuts. Use the top-right arrow on LinkHub to reveal edit controls; each shortcut can be edited or deleted.
- Five ambient scenes, Zen mode, fullscreen mode, and responsive mobile layout.
- Preferences, custom music URL, collapsed music state, timer durations, and shortcuts saved in localStorage. Active timer and stopwatch sessions intentionally reset on refresh.

Spotify and Google Fonts require internet. Spotify controls, playback duration, login, and regional availability are governed by Spotify. The local backdrop and system font fallback work without internet. Fullscreen may be restricted inside embedded previews. Timer chimes are unlocked by clicking Start; browsers may suppress audio or throttle inactive tabs, and this is not a system alarm that runs after the page is closed.

## Files
- `index.html`: accessible semantic markup and dialogs
- `style.css`: responsive styling, themes, and motion preferences
- `app.js`: state, timers, Spotify, LinkHub, and UI behavior
- `assets/forest.jpg`: local nature photograph from Unsplash
