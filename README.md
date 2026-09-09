# Screenshot Path to Clipboard

> [!IMPORTANT]
> This project has been accepted into the official Windhawk mod collection.
>
> **[View the maintained source →](https://github.com/ramensoftware/windhawk-mods/blob/main/mods/screenshot-path-to-clipboard.wh.cpp)**
>
> **[View the merged pull request →](https://github.com/ramensoftware/windhawk-mods/pull/4708)**

A [Windhawk](https://ramensoftware.com/windhawk) mod that watches the Windows Screenshots folder and copies the full path of every new screenshot to the clipboard, so you can paste it straight into any app without digging through File Explorer.

## Installation

Search for **Screenshot Path to Clipboard** in Windhawk and click install. That's it!

## Usage

- Take a screenshot (Win+PrintScreen, Snipping Tool, etc.)
- The full path to the new `.png` is copied to the clipboard automatically
- Paste (Ctrl+V) anywhere the path is needed

## Notes

- Runs as a dedicated background process and watches the Screenshots known folder (`FOLDERID_Screenshots`) with `ReadDirectoryChangesW` — no polling.
- Only `.png` files trigger a clipboard update.
- No configuration is needed; the folder is resolved via the shell so it still works if the Screenshots folder has been relocated, e.g. by OneDrive.
