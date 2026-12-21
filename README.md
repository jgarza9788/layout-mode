# Layout Mode

A Noctalia bar widget that shows the layout of the focused [Umbriel](#requirements) workspace and lets you switch it with a click.

- **Plugin ID:** `jgarza/layout-mode`
- **Version:** 1.2.0
- **Plugin API:** 55
- **License:** MIT

## Screenshots

Shown on a vertical bar, with Scrolling as the active layout.

| | Minimal | Pill | Chips | Indicator |
|---|:---:|:---:|:---:|:---:|
| **All icons** | ![All icons, minimal](screenshots/all-minimal.png) | ![All icons, pill](screenshots/all-pill.png) | ![All icons, chips](screenshots/all-chips.png) | ![All icons, indicator](screenshots/all-indicator.png) |
| **Single icon** | ![Single icon, minimal](screenshots/single-minimal.png) | ![Single icon, pill](screenshots/single-pill.png) | ![Single icon, chips](screenshots/single-chips.png) | ![Single icon, indicator](screenshots/single-indicator.png) |

## Features

- Shows the current layout of the focused workspace: **Scrolling**, **Master**, **Floating** (stacking) or **Dwindle**.
- Updates live from Umbriel's workspace event stream, and polls every 3 seconds as a fallback.
- Click to cycle through Scrolling → Master → Floating, the same as `Super+Ctrl+L`.
- An "all icons" view shows every layout so you can jump straight to one.
- Four visual styles, and support for both horizontal and vertical bars.

## Layouts

| Layout    | Icon                   | In the cycle |
|-----------|------------------------|--------------|
| Scrolling | `layout-columns`       | Yes          |
| Master    | `layout-sidebar-right` | Yes          |
| Floating  | `squares`              | Yes          |
| Dwindle   | `layout-grid`          | No (shown only while it's active) |

An unknown layout is shown with the `layout-board` icon.

## Settings

### View

| Value              | Behavior |
|--------------------|----------|
| `single` (default) | One icon for the current layout. Click to cycle. |
| `all`              | Every layout icon, with the active one highlighted. Click an icon to switch to that layout. |

### Style

| Value               | Look |
|---------------------|------|
| `minimal` (default) | Plain icons. The active one is larger and uses the accent color. |
| `pill`              | A rounded track, with the active layout in a filled accent pill. |
| `chips`             | Each icon in its own outlined tile. The active tile is filled. |
| `indicator`         | Icons of equal size. A small accent bar marks the active one (under the icon on a horizontal bar, beside it on a vertical one). |

Changes to these settings take effect within one update interval (about 3 seconds).

## Requirements

- Noctalia with plugin API 55
- The Umbriel compositor, with the `umbriel` CLI on your `PATH`. The widget uses:
  - `umbriel workspaces` to read the current state
  - `umbriel subscribe workspaces` for live updates
  - `umbriel msg workspace-set-layout …` to change the layout

## Installation

Put this directory in your Noctalia plugins folder:

```
~/.local/share/noctalia-plugins/layout-mode/
```

Then enable **Layout Mode** in Noctalia and add its widget to your bar.

## Files

```
layout-mode/
├── plugin.toml          # Plugin manifest and widget settings
├── widget.luau          # Bar widget
├── screenshots/         # Images used in this README
└── translations/
    └── en.json          # English strings for the settings
```

## License

MIT
