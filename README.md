# Heldback releases

Downloads for [Heldback](https://heldback.app), a macOS menu bar app that keeps notification banners from landing under your cursor. Heldback was called NotNow up to version 0.3.0, and this repository was `notnow-releases`.

- **Downloads:** each version is a [release](https://github.com/grikomsn/heldback-releases/releases) with a notarised `Heldback-<version>.zip`. Releases from before the rename are deprecated: get the latest instead.
- **Updates:** Heldback checks for them through [Sparkle](https://sparkle-project.org), using the feed at <https://heldback.app/appcast.xml>, which links to the zips here. Every update is signed, and Heldback installs only updates that carry a valid signature.

Heldback is free to use. Versions before 1.0 asked for a licence key after a trial: update, and that's gone. The app's source isn't public, and using it is covered by its [terms](https://heldback.app/terms/).

Releases here are made by Heldback's `scripts/publish.sh`, which also adds them to the feed. Don't delete or rename a release's zip: the feed, and any copy of Heldback that hasn't updated yet, points at it.
