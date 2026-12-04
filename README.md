# Core

Core is a keyboard-first launcher for Windows 10 (version 1809 or later) and Windows 11 (x64). Press **Alt+Space** to find an app, do a calculation, or run a shell command. Type `!` to browse tools such as the media player, volume mixer, and clipboard history.

[Download Core for Windows](https://github.com/pleiades-org/Core/releases/latest) · [Pleiades](https://www.pleiades.org.uk/)

<img src=".github/preview.png" width="640" alt="Core finding Windows PowerShell and Windows PowerShell ISE as you type power">

## Install or upgrade

- **New install** — Download `Core-Setup-0.2.6.exe` from the [Core Qt 0.2.6 release](https://github.com/pleiades-org/Core/releases/tag/v0.2.6). Setup includes the Qt runtime and installs for your Windows account. Windows may show an unknown-publisher prompt because the installer is unsigned.
- **Portable** — Extract `Core-windows-x64-0.2.6.zip` from the same release. Open `Core/core-launcher.exe` and keep its adjacent files together.
- **Using original Core** — Update to **Core 2.7.4**, then choose **Switch to Core Qt** from the tray menu. Quit any running Qt copy before switching. Your existing launcher shortcut carries over, including the original **Ctrl+Alt+Space** default.

The upgrade imports appearance, shortcuts, display and media preferences, compatible library entries, and history. Core keeps copies of the original settings and history in the Qt profile’s `legacy-v2` folder. You can also import from **Settings → Backup & data**. Spotify account sign-in and Spotify Connect volume belong to the original launcher. Qt uses Windows media sessions and audio controls.

## Find, calculate, and run

| In Core | What happens |
| --- | --- |
| Type an app name | Use **↑** and **↓** to select a result, then **Enter** to open it. |
| Press **Alt+Enter** on a result | Open its actions, such as copying its destination or assigning a nickname. |
| Type `9(4+3)` or `10 kg to lb` | See the answer as you type. Press **Enter** to copy it. |
| Type `!media` or `!mix` | See the current track and playback controls, or adjust volume for individual apps. |
| Type `!clip` or `!files` | Browse clipboard previews or search the folders you chose. Enable each feature in Settings first. |
| Type `!term` | Run a shell command inside Core. Use **Ctrl+Enter** to run it in a separate terminal. |
| Press **Esc** | Go back from a tool, or hide the launcher from the main view. |

### Calculator

Parentheses and implicit multiplication work directly in the search field. Here, `9(4+3)` evaluates to **63**.

<img src=".github/calculator.png" width="640" alt="Core’s calculator showing 63 for the expression 9(4+3)">

### Terminal

Open `!term` and choose a shell. Its output stays in the launcher, and **↑** recalls previous commands.

<img src=".github/terminal.png" width="640" alt="Core’s terminal showing a PowerShell directory listing for an example project">

## Settings and updates

Under **Settings → General → Bang prefix**, choose the punctuation that starts a tool, such as `@media` or `#mix`. Existing `!` shortcuts still work. Type `@taskbar` or `@start` and press **Enter** to focus the Windows taskbar or open Start.

Press **Ctrl+,** or open **Settings** from the tray. Search the sidebar to find a setting. **Appearance** controls fonts, corners, window placement, and frosted glass. **Library** holds your quicklinks, aliases, and custom bangs. Choose **Save** to apply changes.

Under **Updates**, choose automatic updates, notifications only, or off. Enter `@update` for a manual check. The public Qt build verifies signed updates from GitHub without requiring an account.

## Original Core source

The Windows downloads on the [releases page](https://github.com/pleiades-org/Core/releases/latest) include the current Qt launcher. The source tree in this public repository is the original Rust launcher. Its build instructions, commands, and Spotify integration are documented in the [original Core README](https://github.com/pleiades-org/Core/blob/v2.7.2/README.md).
