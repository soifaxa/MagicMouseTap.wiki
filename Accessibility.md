# Accessibility permission

Magic Mouse Tap needs **Accessibility** access to post synthetic mouse clicks. Without it, taps are detected but clicks are not delivered.

## First launch

On first launch, macOS usually prompts for Accessibility access. Approve the prompt, then open the menu bar icon once so listening can start (no relaunch required).

## Enable manually

If there was no prompt, or clicks still do not work:

1. Open **System Settings → Privacy & Security → Accessibility**
2. Enable **Magic Mouse Tap**
3. Click the menu bar mouse icon → ensure **Tap to Click** is checked

You can also choose **Open Accessibility Settings…** from the app’s menu bar menu.

## After granting permission

Open the menu bar menu once. The app starts the multitouch listener when the menu is shown after Accessibility is allowed.

## Tips

- If you rebuild or move the `.app`, macOS may treat it as a new app — re-enable it in Accessibility.
- Ad-hoc signing keeps a more stable identity than an unsigned binary, so permissions are less likely to reset between rebuilds of the same signed build.
