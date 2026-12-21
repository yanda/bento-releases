# Bento

Bento organizes macOS menu bar icons into categories and a **••• More** menu. Pin the icons you use often, give groups their own symbols, and save separate layouts for built-in and external displays.

This repository distributes signed, notarized builds for Apple silicon and Intel Macs running macOS 15 or later.

## Upgrading from CleanBar or Bento 0.5

Quit the previous app. If you use Homebrew, run `brew update` followed by `brew upgrade --cask yanda/tap/bento`. If you installed manually, replace the previous app in Applications.

Bento 0.6 uses the new identifier `com.yanda.Bento`. macOS may ask you to approve Accessibility again on each Mac. Select the current `/Applications/Bento.app`. Bento automatically imports saved layouts, updates its built-in icon names and preserves category order and display profiles.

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
