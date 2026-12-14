# Homebrew tap for OSX Stats Nano

Install [OSX Stats Nano](https://hefeicoder.github.io/osx_stats_nano/), an ultra-lightweight macOS menu bar system monitor.

```sh
brew install hefeicoder/tap/osx-stats-nano
```

Run `osx-stats-nano` to launch it. Homebrew adds this tap automatically and builds the app locally from the original release tag. You’ll need macOS 13 or later and Swift 5.9 or newer. If the Xcode Command Line Tools are missing, run `xcode-select --install` first.

## Update or remove

Quit Nano before upgrading or removing it.

```sh
brew update
brew upgrade hefeicoder/tap/osx-stats-nano
```

To remove the app, run `brew uninstall hefeicoder/tap/osx-stats-nano`. Your configuration file stays in place.

## Distribution

[hefeicoder/osx_stats_nano](https://github.com/hefeicoder/osx_stats_nano) is the home of the app’s [source](https://github.com/hefeicoder/osx_stats_nano/tree/main/Sources), [releases](https://github.com/hefeicoder/osx_stats_nano/releases) and [issues](https://github.com/hefeicoder/osx_stats_nano/issues). This repository only distributes its Homebrew formula.
