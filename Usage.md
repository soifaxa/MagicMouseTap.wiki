# Usage

## Tap to click

| Action | Result |
|--------|--------|
| Short tap on the **left** half of the surface | Primary (left) click |
| Short tap on the **right** half | Secondary (right) click |
| Hold, then move | Drag & drop / sliders |
| Double / triple tap | Multi-click (as on a trackpad) |

Physical button clicks still work; tapping is an additional input.

Scroll and multi-finger gestures are ignored (movement / multi-lift filters).

## Menu bar

The app runs as a menu bar accessory (mouse icon).

| Menu item | Action |
|-----------|--------|
| **Tap to Click** | Toggle tapping on/off |
| **Open Accessibility Settings…** | Jump to System Settings |
| **Reconnect Mouse** (`⌘R`) | Restart multitouch listening (useful after sleep / Bluetooth reconnect) |
| **Quit Magic Mouse Tap** (`⌘Q`) | Quit the app |

## Launch at login

**System Settings → General → Login Items → +** → add `MagicMouseTap.app`.

## After sleep or Bluetooth reconnect

If taps stop working after the Mac wakes or the mouse reconnects:

1. Use **Reconnect Mouse** from the menu, or
2. Toggle **Tap to Click** off and on
