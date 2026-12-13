# Counter

A simple counter that works at any window size, from full screen down to a thin strip beside your main work.

**Use it:** https://rahulchalla.com/counter

## Features

- **Floats on top:** in Chrome and Edge, press `F` to pop the counter out into a small window that stays above other apps. Other browsers open a small separate window instead.
- **Fits any size:** the number and buttons rearrange to suit the window.
- **Multiple counters:** each has its own name, color, step size and optional goal.
- **Undo:** for counts, resets and deleted counters.
- **Customizable:** light or dark theme, digit style, click sound and animations.
- **Private:** counts are saved only in your browser (`localStorage`).

## Shortcuts

| Key | Action |
| --- | --- |
| `Space`, `↑`, `+` | Add |
| `Backspace`, `↓`, `−` | Subtract |
| `Z` | Undo |
| `R` | Reset |
| `F` | Float on top |
| `1` to `9` | Switch counter |

## Run it locally

There is no build step and nothing to install. The whole app is `index.html`.

```bash
python -m http.server 8000
```

Then open http://localhost:8000.

## Publishing

Pushing to `main` updates https://rahulchalla.com/counter through GitHub Pages, usually within a minute or two.
