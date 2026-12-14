# DebugHero Homebrew tap

Homebrew formula of `debugctl` and `debugd`, the DebugHero CLI and daemon,
for macOS and Linux.

## Install

```shell
brew install debughero-labs/tap/debughero
```

Start the daemon in the background (it also starts at login):

```shell
brew services start debughero
```

Then log in:

```shell
debugctl login
```

## Update

```shell
brew upgrade debughero
brew services restart debughero
```

Documentation: https://docs.debughero.dev

The release workflow updates the formula. Do not change it by hand.
