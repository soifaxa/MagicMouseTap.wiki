# Magic Mouse Tap

Menu bar utility that adds **tap to click** to the Apple Magic Mouse (1 & 2) on macOS.

The Magic Mouse has a multitouch surface but no system “Tap to click” setting. This app listens for short taps via Apple’s private `MultitouchSupport` framework and posts left/right mouse clicks.

## Features

- Tap the **left** half of the surface → primary click
- Tap the **right** half → secondary (right) click
- Hold then move → drag & drop / sliders
- Double / triple tap supported
- Toggle on/off from the menu bar
- Reconnect after sleep / Bluetooth reconnect

## Requirements

- macOS 13 or later
- Apple Magic Mouse connected (Bluetooth or Lightning/USB)
- [Accessibility permission](Accessibility) (to post click events)

## Quick start

1. [Install](Installation) the latest release
2. Grant [Accessibility](Accessibility) access
3. See [Usage](Usage) for taps, dragging, and the menu bar

## Documentation

| Page | Description |
|------|-------------|
| [Installation](Installation) | Download and install from Releases |
| [Accessibility](Accessibility) | Grant macOS Accessibility permission |
| [Usage](Usage) | Taps, drag, menu bar, launch at login |
| [Building from Source](Building-from-Source) | Build with `build.sh` |
| [FAQ](FAQ) | Common issues and notes |

## Links

- [GitHub repository](https://github.com/soifaxa/MagicMouseTap)
- [Releases](https://github.com/soifaxa/MagicMouseTap/releases)
- [Report an issue](https://github.com/soifaxa/MagicMouseTap/issues)
