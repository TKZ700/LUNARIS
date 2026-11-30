# LUNARIS

LUNARIS is a deep-violet, liquid-glass bar for Windows. Everything lives on one 40px top bar: a launcher, a keyboard-shortcut panel, Komorebi workspaces and controls, a taskbar with hover previews, a centered clock between a media pill and a live audio visualizer, and a right cluster made of a grouped system capsule, a network capsule, language, volume, notifications and power.

The surfaces are one family: dark glass capsules with a hairline lavender edge and soft 11px corners. Colour is reserved for state — green, yellow and red for load, a lighter purple segment for the network readout, red when the connection drops. Numbers use a monospaced Nerd Font with fixed columns, so the bar does not twitch as values change.

CPU, RAM, GPU and weather share a single grouped pill: left-click opens their popups, right-click swaps to the alternate label. The network pill keeps download and upload speeds in one capsule behind a cellular glyph and holds a fixed width. Menus, tooltips and the media/volume panels reuse the same glass recipe.

## Installation

1. Install [YASB](https://github.com/amnweb/yasb) 2.0.9 or newer and make sure the default bar works.
2. Install the fonts listed under **Requirements**.
3. Copy `config.yaml` and `styles.css` into your YASB configuration directory (usually `%USERPROFILE%\.config\yasb`), replacing the existing files.
4. Reload YASB (or restart it).
5. For the workspace and Komorebi control widgets, start Komorebi with `komorebic start --whkd`.

## Theme structure

```
LUNARIS/
├── config.yaml
└── styles.css
```

## Features

- 40px full-width top bar on every monitor
- Deep-violet glass capsules, 11px corners, hairline lavender edges
- Grouped CPU / RAM / GPU / weather pill with progress rings
- Single network capsule with fixed-width download and upload readouts
- Media pill with artwork, scrolling title and glass controls
- Native audio visualizer with a purple gradient
- Taskbar with hover previews and per-state highlights
- Native `whkd` keyboard-shortcut panel (no AutoHotkey)
- Komorebi workspaces and control
- Glass popups for volume, language, notifications and power
- Monospaced numeric columns so labels keep their width
- Semantic colours only: green / yellow / red for load, red for a disconnected network

## Widgets

- Home
- Shortcuts (`whkd`)
- Komorebi Workspaces
- Komorebi Control
- Taskbar
- Clock
- Media
- Audio Visualizer
- Systray
- Grouped Widgets (Memory, CPU, GPU, Weather)
- Traffic
- Language
- Volume
- Notifications
- Power Menu

## Requirements

- Windows 10 or Windows 11
- [Outfit](https://fonts.google.com/specimen/Outfit)
- [JetBrainsMono Nerd Font](https://www.nerdfonts.com/font-downloads) (the Propo / `JetBrainsMono NFP` variant is used for numbers)
- Segoe Fluent Icons (included with Windows 11)
- [Komorebi](https://github.com/LGUG2Z/komorebi) and `whkd` for the workspace, control and shortcut widgets

The theme uses only native YASB widgets — no scripts, DLLs, executables or AutoHotkey files.

## Customisation

All colours, fonts and spacing live in the `:root` block at the top of `styles.css`:

```css
--purple-500: #7159b3;
--purple-300: #b39ee8;
--text-primary: #f2eeff;
--font-name-primary: "Outfit", "JetBrainsMono NFP", "Vazirmatn", "Segoe UI";
--margin-widget: 4px 0;
```

Change the purple scale to re-tint the whole theme; the semantic colours (`--green`, `--yellow`, `--red`) are used only for state.

## Notes

- The weather widget uses Open-Meteo and needs no API key.
- The Komorebi widgets stay quiet when Komorebi is not running; the rest of the bar is unaffected.
- The grouped pill expects its children (`memory`, `cpu`, `gpu`, `open_meteo`) to stay defined in `config.yaml`.

## Screenshots

Preview images are uploaded with the submission and shown in the YASB theme gallery.
