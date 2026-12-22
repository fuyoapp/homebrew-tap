# Homebrew Tap for Luan

This tap provides the Homebrew cask for [Luan](https://luan.fuyo.app/), a menu bar app that plays sound cues for your coding workflow on macOS.

## Install

```sh
brew install --cask fuyoapp/tap/luan
```

This single command adds the tap and installs Luan. Luan requires Apple Silicon and macOS 15 or later.

## Updates

Luan updates itself from within the app, so you don't need to run `brew upgrade` to stay current.

## Uninstall

First, in Luan under **Settings > Integrations**, remove the hooks Luan added to Claude Code, Codex, Grok, Antigravity, Copilot and Cursor. Homebrew can't remove them for you.

Then uninstall the app. Your settings and sounds stay on your Mac:

```sh
brew uninstall --cask luan
```

To also delete everything in `~/.luan`, including your settings and sounds, plus Luan's preferences, logs, caches and web data in `~/Library`, use `--zap`:

```sh
brew uninstall --zap --cask luan
```

## More

Website: https://luan.fuyo.app/
