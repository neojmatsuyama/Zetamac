# Zetamac for iPhone

A fast mental-math drill in the style of the classic [Zetamac arithmetic game](https://arithmetic.zetamac.com/), built for iPhone. It also works on a computer. Solve as many problems as you can in 120 seconds.

### ▶ [Play now: neojmatsuyama.github.io/Zetamac](https://neojmatsuyama.github.io/Zetamac/)

<p align="center">
  <img src="docs/settings.png" width="240" alt="Settings screen">
  &nbsp;
  <img src="docs/game.png" width="240" alt="Game screen">
  &nbsp;
  <img src="docs/results.png" width="240" alt="Results screen">
</p>

## How to play

A problem appears. Type the answer on the keypad. **As soon as it's correct, the next problem appears.** There's no Enter key and no penalty for wrong guesses. Your score is the number of problems you solve before time runs out.

## Default rules (the same as Zetamac)

| Operation      | Problems                             |
| -------------- | ------------------------------------ |
| Addition       | (2 to 100) + (2 to 100)              |
| Subtraction    | Addition problems in reverse         |
| Multiplication | (2 to 12) × (2 to 100)               |
| Division       | Multiplication problems in reverse   |
| Duration       | 120 seconds (also 30, 60, 300, 600)  |

You can switch each operation on or off and change every range on the settings screen.

## Features

- **Built for the phone:** an on-screen number pad, so the iOS keyboard never covers the problem
- **Works on a computer too:** the same link switches to a keyboard layout, where you type answers and press Enter to start or replay
- **Score history:** your best, average and a trend chart for each settings combination
- **Feedback:** a green flash and a haptic tap (iOS 18+) on each correct answer, which you can turn off
- **Works offline** once installed, and follows your phone's light or dark mode
- **Private:** scores stay on your device, with no accounts and no tracking

## Install on iPhone

1. Open the [game link](https://neojmatsuyama.github.io/Zetamac/) in **Safari**.
2. Tap **Share**, then **Add to Home Screen**.
3. Launch it from the home screen icon to get the full-screen app.

On Android, open the link in Chrome and choose **Install app** or **Add to Home screen**. On a computer, just open the link: the keypad disappears and you type answers on your keyboard.

## Development

It's plain HTML, CSS and JavaScript, with no build step and no dependencies.

```
index.html             screens and layout
style.css              styles (light and dark)
app.js                 game logic, settings, history
sw.js                  offline cache (service worker)
manifest.webmanifest   home-screen app metadata
icons/                 app icons
docs/                  README screenshots
```

To run it locally:

```
python3 -m http.server 8000
```

Then open http://localhost:8000.

When you change an app file, bump `VERSION` in `sw.js` so installed copies pick up the update. GitHub Pages deploys the `main` branch automatically.
