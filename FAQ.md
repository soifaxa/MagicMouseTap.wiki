# FAQ

## Taps do nothing

1. Confirm **Tap to Click** is checked in the menu bar menu.
2. Confirm [Accessibility](Accessibility) is enabled for Magic Mouse Tap.
3. Open the menu bar menu once after granting Accessibility.
4. Try **Reconnect Mouse**.
5. Confirm a Magic Mouse is connected (Bluetooth or Lightning/USB).

## Right-click does not work

Tap the **right half** of the Magic Mouse surface. The left half is always a primary click.

## The app was blocked by Gatekeeper

See [Installation](Installation) — releases are ad-hoc signed, not notarized. Use right-click → **Open**, or clear the quarantine attribute.

## Does this replace physical clicks?

No. Physical clicks still work. Tapping is extra.

## Will this work on the App Store?

No. It uses the undocumented `MultitouchSupport.framework`.

## Scroll / gestures stopped working

They should still work via the system Magic Mouse driver. This app ignores scroll and multi-finger gestures for its own tap detection; it does not disable system gestures.

## After a macOS update, taps broke

Private frameworks can change. Open an [issue](https://github.com/soifaxa/MagicMouseTap/issues) with your macOS version, or rebuild from the latest source if a fix has been pushed.

## Accessibility keeps resetting after rebuild

Prefer the release (or `./build.sh` ad-hoc signed) app in a fixed location such as `/Applications`. Moving or replacing unsigned builds often looks like a new app to macOS.
