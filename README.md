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

Already installed through `hefeicoder/nano`? Keep using `brew upgrade hefeicoder/nano/osx-stats-nano`. Both taps follow the same releases. You only need one.

## Distribution

[hefeicoder/osx_stats_nano](https://github.com/hefeicoder/osx_stats_nano) is the home of the app’s [source](https://github.com/hefeicoder/osx_stats_nano/tree/main/Sources), [releases](https://github.com/hefeicoder/osx_stats_nano/releases) and [issues](https://github.com/hefeicoder/osx_stats_nano/issues). This repository only distributes its Homebrew formula.

The [publish workflow](https://github.com/hefeicoder/homebrew-tap/actions/workflows/nano.yml) checks for updates every four hours. It verifies the latest release tag, source checksum and formula against the tagged source before copying the formula. A fresh macOS runner tests the public install command after each update.

Maintainers can run the workflow manually for immediate distribution. If GitHub pauses scheduled runs after [60 days of inactivity](https://docs.github.com/en/actions/how-tos/manage-workflow-runs/disable-and-enable-workflows), re-enable the workflow and run it once.
