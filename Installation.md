# Installation

## Install from release (recommended)

Download the latest `.app` from the [Releases](https://github.com/soifaxa/MagicMouseTap/releases) page.

1. Download **MagicMouseTap-*-macos.zip**
2. Unzip and move `MagicMouseTap.app` to `/Applications`
3. Open the app (right-click → **Open** if Gatekeeper blocks it — the release is ad-hoc signed, not notarized)
4. Grant [Accessibility](Accessibility) access

### Example (v1.0.1)

```bash
curl -L -o MagicMouseTap.zip \
  https://github.com/soifaxa/MagicMouseTap/releases/download/v1.0.1/MagicMouseTap-1.0.1-macos.zip
unzip MagicMouseTap.zip
mv MagicMouseTap.app /Applications/
open /Applications/MagicMouseTap.app
```

## Gatekeeper / “app can’t be opened”

Releases are **ad-hoc signed**, not notarized by Apple. If macOS blocks the app:

1. Right-click `MagicMouseTap.app` → **Open**
2. Confirm in the dialog

Or remove the quarantine attribute:

```bash
xattr -dr com.apple.quarantine /Applications/MagicMouseTap.app
```

## Build from source

See [Building from Source](Building-from-Source).

## Next step

Grant [Accessibility](Accessibility) permission so the app can post click events.
