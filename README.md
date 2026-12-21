# Bento

Bento organizes macOS menu bar icons into categories and a **••• More** menu. Pin the icons you use often, give groups their own symbols, and save separate layouts for built-in and external displays.

This repository distributes signed, notarized builds for Apple silicon and Intel Macs running macOS 15 or later.

## Upgrading from CleanBar

Quit CleanBar before upgrading. Homebrew users can run `brew update` and `brew upgrade --cask yanda/tap/bento`, then open Bento. If you installed manually, move the old app out of Applications before opening Bento. On first launch Bento imports your existing layout if needed, leaving the original file in place for rollback.

## Install

```sh
brew install --cask yanda/tap/bento
open /Applications/Bento.app
```

You can also download the ZIP from [Releases](https://github.com/yanda/bento-releases/releases/latest), extract it, and move Bento to `/Applications`.

Open Bento and grant Accessibility access when prompted. Bento uses this permission to find, move and click menu bar items. Choose **••• → Edit Layout…** to group icons and change their order.

## Privacy and compatibility

Bento stores layouts on your Mac. It has no analytics, network client or screen capture. Quit Bento to release its icon filters. macOS may retain your icon order.

Some features use undocumented macOS 27 behavior and may change with system updates. If Bento cannot verify the icon positions, it leaves the icons visible. **Hide by App** is an optional session setting that can also hide Live Activities.

## Update or remove

Quit Bento before upgrading with `brew upgrade --cask yanda/tap/bento`. Open it again from Applications.

To remove a Homebrew installation, quit Bento, run `brew uninstall --cask yanda/tap/bento`, and revoke its Accessibility access. Your layout stays in `~/Library/Application Support/Bento/`.
