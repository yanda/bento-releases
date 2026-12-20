# CleanBar

CleanBar organizes macOS menu bar icons into categories and a **••• More** menu. Pin the icons you use often, give groups their own symbols, and save separate layouts for built-in and external displays.

This repository distributes signed, notarized builds for Apple silicon and Intel Macs running macOS 15 or later.

## Install

```sh
brew install --cask yanda/tap/cleanbar
open /Applications/CleanBar.app
```

You can also download the ZIP from [Releases](https://github.com/yanda/cleanbar-releases/releases/latest), extract it, and move CleanBar to `/Applications`.

Open CleanBar and grant Accessibility access when prompted. CleanBar uses this permission to find, move and click menu bar items. Choose **••• → Edit Layout…** to group icons and change their order.

## Privacy and compatibility

CleanBar stores layouts on your Mac. It has no analytics, network client or screen capture. Quit CleanBar to release its icon filters. macOS may retain your icon order.

Some features use undocumented macOS 27 behavior and may change with system updates. If CleanBar cannot verify the icon positions, it leaves the icons visible. **Hide by App** is an optional session setting that can also hide Live Activities.

## Update or remove

Quit CleanBar before upgrading with `brew upgrade --cask yanda/tap/cleanbar`. Open it again from Applications.

To remove a Homebrew installation, quit CleanBar, run `brew uninstall --cask cleanbar`, and revoke its Accessibility access. Your layout stays in `~/Library/Application Support/CleanBar/`.
