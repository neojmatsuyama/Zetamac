# Zetamac

A fast mental-math drill in the style of the classic [Zetamac arithmetic game](https://arithmetic.zetamac.com/). Solve as many problems as you can in 120 seconds. It runs in any browser on a phone, tablet or computer, with nothing to install and no sign-up.

### ▶ [Play now: neojmatsuyama.github.io/Zetamac](https://neojmatsuyama.github.io/Zetamac/)

<p align="center">
  <img src="docs/desktop.png" width="720" alt="Playing on a computer">
</p>
<p align="center">
  <img src="docs/settings.png" width="200" alt="Settings on a phone">
  &nbsp;
  <img src="docs/game.png" width="200" alt="Playing on a phone">
  &nbsp;
  <img src="docs/results.png" width="200" alt="Results on a phone">
</p>

## How to play

A problem appears and you enter the answer. **As soon as it's correct, the next problem appears.** There's no Enter key and no penalty for wrong guesses. Your score is the number of problems you solve before time runs out.

| On a computer                       | On a phone or tablet                   |
| ----------------------------------- | -------------------------------------- |
| Type answers on your keyboard       | Tap answers on the on-screen keypad    |
| **Enter** starts a game or replays  | Tap **Start** or **Try again**         |
| **Backspace** deletes, **Esc** clears | **⌫** deletes, **C** clears           |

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

- **One link, every device:** the layout adapts to the screen. Computers get a keyboard-driven layout, and phones get a touch keypad that keeps the system keyboard out of the way.
- **Score history:** your best, average and a trend chart for each settings combination
- **Feedback:** a green flash on each correct answer, plus a haptic tap on iPhone (iOS 18+). You can turn this off.
- **Installable and offline:** add it to your home screen or install it as an app, and it keeps working without a connection
- **Light and dark mode:** it follows your system setting
- **Private:** scores stay in your browser, with no accounts and no tracking

## Install as an app (optional)

You can just play in the browser. To install it as an app instead:

- **iPhone or iPad:** open the link in Safari, then tap **Share → Add to Home Screen**.
- **Android:** open the link in Chrome, then choose **Install app** or **Add to Home screen** from the menu.
- **Chrome or Edge on a computer:** click the install icon in the address bar, or open the menu and choose **Install Zetamac** (in Edge: **Apps → Install this site as an app**).

## Development

It's plain HTML, CSS and JavaScript, with no build step and no dependencies.

```
index.html             screens and layout
style.css              styles (phone, desktop, light and dark)
app.js                 game logic, settings, history
sw.js                  offline cache (service worker)
manifest.webmanifest   app metadata for installing
icons/                 app icons
docs/                  README screenshots
```

To run it locally:

```
python3 -m http.server 8000
```

Then open http://localhost:8000.

When you change an app file, bump `VERSION` in `sw.js` so installed copies pick up the update. GitHub Pages deploys the `main` branch automatically.
