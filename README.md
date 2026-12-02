<p align="center">
  <img src="docs/assets/icon.png" width="128" height="128" alt="lang-fn app icon">
</p>

<h1 align="center">lang-fn</h1>

<p align="center">
  <strong>Switch languages. Keep typing.</strong><br>
  Switch input languages almost instantly with the Fn key —<br>
  without waiting for the macOS input-source animation.
</p>

<p align="center">
  <a href="https://github.com/LexxZone/lang-fn/raw/refs/heads/main/release/lang-fn.zip"><img src="docs/assets/download.svg" width="352" alt="Download for macOS — free for personal use, macOS 13 or later"></a>
</p>

<p align="center">
  <a href="#releases"><img src="docs/assets/version.svg?v=0.0.2" alt="Version 0.0.2"></a>
  <img src="docs/assets/macos.svg" alt="macOS 13 or later">
  <img src="docs/assets/architecture.svg" alt="Apple Silicon and Intel Macs">
  <a href="LICENSE"><img src="docs/assets/license.svg" alt="License: Personal Use"></a>
</p>

<p align="center">
  <img src="lang-fn.jpg" width="510" alt="lang-fn settings window showing switching modes, menu bar and login options, and Accessibility status">
</p>

<p align="center">
  <a href="#features">Features</a> ·
  <a href="#getting-started">Getting started</a> ·
  <a href="#troubleshooting">Troubleshooting</a> ·
  <a href="#license">License</a>
</p>

## Why lang-fn

Switching input languages with the standard macOS controls can feel slow while the input-source animation finishes.
If you start typing before the switch takes effect, you may end up entering text in the wrong keyboard layout.
lang-fn lets you switch input languages almost instantly, so you can keep typing without waiting.

A lightweight macOS app that switches input languages with a single press of the Fn (🌐) key.

In **On press** mode, switching happens directly, without an artificial delay or waiting for the system input-source animation to finish.

## Features

- Cycle through enabled, selectable input sources.
- Choose between two switching modes:
  - **On press** — switch immediately when Fn is pressed.
  - **On release** — switch after a single Fn tap shorter than 400 ms.
- In On release mode, holding Fn or combining it with other keys prevents switching.
- Access settings through the optional `fn` menu bar icon.
- Run without a Dock icon.
- Optionally launch at login.
- View Accessibility permission status directly in settings.

In On press mode, Fn also switches the input language at the beginning of an Fn keyboard shortcut.

Reopening the app brings its existing settings window to the front, including when minimized.
This also works when the menu bar icon is hidden.

**Close settings** and the window's red close button close only the settings window.
The app continues running.

**Quit** exits the app completely.

## Requirements

- macOS 13 or later.
- Apple Silicon or Intel Mac.

The app uses native Apple frameworks and has no third-party package dependencies.

## Getting started

1. Download [lang-fn.zip](release/lang-fn.zip) and extract it.
2. Copy `lang-fn.app` to `/Applications`.
3. Open the app. If you encounter problems, see [Troubleshooting](#troubleshooting).
4. In macOS Keyboard settings, set the Fn / 🌐 key action to **Do Nothing** to prevent duplicate switching.
5. Click **Grant access** and enable Accessibility access for lang-fn.
6. Return to the app and select your preferred switching mode.

A green checkmark next to **Grant access** indicates that macOS confirms Accessibility access for the running application.

Launch at login is disabled by default and can be enabled in settings.

The app does not change the system input-source indicator settings or restart system processes.
macOS indicators may still appear; the app does not wait for their animations.

## Troubleshooting

### macOS blocks the app from opening

If macOS says that the developer cannot be verified or that Apple cannot check the app for malicious software, follow these steps for a copy downloaded from this official repository:

1. Try opening `lang-fn.app` once and dismiss the warning.
2. Open **Apple menu → System Settings → Privacy & Security**.
3. Scroll down to the **Security** section and find the message about `lang-fn` being blocked.
4. Click **Open Anyway** and authenticate if prompted.
5. Click **Open** in the confirmation dialog.

If **Open Anyway** is not visible, try opening the app again, then return to **Privacy & Security**.
After approval, macOS saves an exception for the app so you can open it normally.
See [Apple's instructions for opening apps safely](https://support.apple.com/en-us/102445) for details.

### Input switching and settings

- **Fn switches twice:** check that the system Fn / 🌐 key action is set to **Do Nothing**.
- **Fn does not switch languages:** check Accessibility access and confirm that multiple selectable input sources are enabled.
- **On release does not switch:** use a single Fn tap shorter than 400 ms. Holding Fn or combining it with other keys prevents switching in this mode.
- **Settings are hidden or minimized:** reopen `lang-fn.app` to bring the existing settings window to the front.


## Developer

Developer: Alexey Dvoryaninov

Email: [click here](mailto:lexxzone@gmail.com)

app version 0.0.2

## License

Licensed under the [lang-fn Personal Use License](LICENSE), version 1.0.
Free of charge for personal, non-commercial use only.

## Releases

### v 0.0.2

- Expanded the description in the app's user interface.

### v 0.0.1

- Native macOS application with two Fn switching modes.
- Optional menu bar icon, and launch-at-login support.
- Reopening and restoring the existing settings window.
- Tracking of keys held before Fn in On release mode.
