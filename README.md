# tmux

Electron Highlighter theme for tmux. This sets an opinionated tmux status line using the colorscheme.

![screenshot of the theme](/screenshot.jpg)

## Usage

Copy the contents of `electron_highlighter.conf` into your tmux config file (typically `~/.tmux.conf`). Reload by running `tmux source-file ~/.tmux.conf` and enjoy!

## Electron Highlighter Day (light)

A light variant is available alongside the dark theme. Use the `electron_highlighter_day.conf` file in this
folder the same way you use the dark one. The Day files are generated from the `palette/` repo —
edit the palette there and run `npm run build` to regenerate.
