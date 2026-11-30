# City Hole

A lightweight, ad-free, offline-capable 3D city-swallowing game built for tablets and browsers using HTML5, JavaScript, and Three.js.

## Features

- **Zero Ads & Zero Tracking:** Runs 100% locally in the browser with no external ad networks, analytics, or accounts.
- **Two Kid-Friendly Modes:**
  - **Easy Bots (2m):** A 2-minute match against 5 gentle AI bots that move at 72% speed and wander toward street props rather than aggressively chasing the player.
  - **Zen Free Play:** Unlimited, untimed solo play where city props automatically replenish so the map never runs dry.
- **Custom Hole Colors:** Choose from 5 vibrant hole ring colors before each round.
- **Tablet & Desktop Controls:**
  - **Touchscreens:** Touch and drag anywhere on the screen to steer with a floating virtual thumbstick.
  - **Keyboard:** Use **WASD** or the **Arrow keys**.
- **Offline PWA Support:** Includes a web app manifest (`manifest.json`) and service worker (`sw.js`) so the game and Three.js engine cache locally for offline play.

## Project Structure

```text
├── index.html      # Complete 3D game engine, UI, touch controls, and bot AI
├── manifest.json   # Full-screen landscape PWA configuration for tablets
├── sw.js           # Service worker for offline caching
└── README.md       # Project documentation
