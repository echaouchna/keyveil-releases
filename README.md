# Keyveil releases

Signed and notarized builds of [Keyveil](https://echaouchna.github.io/keyveil-desktop/) for macOS,
and its command for Linux machines and containers. This repository holds only release files.

## macOS

```sh
brew trust echaouchna/tap      # Homebrew asks you to trust a tap before installing from it
brew install --cask echaouchna/tap/keyveil
```

Or download `Keyveil_X.Y.Z_universal.dmg` from [Releases](../../releases). It needs macOS 13 or
later, on Apple silicon or Intel.

## Linux machines and containers on that Mac

```sh
keyveil install-linux                          # on the Mac: into every running OrbStack machine
brew install echaouchna/tap/keyveil-linux      # inside a machine with Homebrew
curl -fsSL https://github.com/echaouchna/keyveil-releases/releases/latest/download/install.sh | sh
```

The install script downloads the command for the machine's processor, checks it against the
release's `SHA256SUMS`, and installs `~/.local/bin/keyveil`. Set `KEYVEIL_VERSION=0.2.0` for a
given release or `KEYVEIL_BIN_DIR` for another folder.

## Checking a download

Every release has a `SHA256SUMS` file:

```sh
shasum -a 256 -c SHA256SUMS --ignore-missing
```

The disk image is signed with a Developer ID and notarized by Apple:

```sh
spctl --assess --type open --context context:primary-signature -v Keyveil_X.Y.Z_universal.dmg
```
