# homebrew-kvirc

Homebrew tap for [KVIrc](https://www.kvirc.net/).

This directory holds the contents of a `kvirc/homebrew-kvirc` tap repository:
copy `Formula/` and this README there. Until that repository exists you can
install from a local tap:

    brew tap-new local/kvirc --no-git
    cp Formula/kvirc.rb "$(brew --repo local/kvirc)/Formula/"
    brew install local/kvirc/kvirc

The `kvirc` cask in homebrew/cask was disabled on 2026-09-01 because the
release DMG is not signed and notarized, so it fails Homebrew's Gatekeeper
check. This tap builds KVIrc from source instead. A locally built app is not
quarantined, so macOS opens it without any Gatekeeper prompt.

## Install

    brew install kvirc/kvirc/kvirc

or, for the current development version:

    brew install --HEAD kvirc/kvirc/kvirc

Then, to launch it from Finder, Launchpad or Spotlight:

    ln -sf "$(brew --prefix)/opt/kvirc/KVIrc.app" /Applications/KVIrc.app

`kvirc` is also available on your PATH.

## Upgrading

    brew upgrade kvirc
