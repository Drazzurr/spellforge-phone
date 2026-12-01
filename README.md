# Spellforge phone app

The phone (home-screen web app) build of Spellforge, a personal custom-card studio.

This repository holds **only Spellforge's own code**: the launcher, service worker,
bridge scripts and icons. It contains no Card Conjurer files, frames, symbols or fonts.
When the app runs, the phone downloads those directly from the public
[Card Conjurer repository](https://github.com/joshbirnholz/cardconjurer) at a fixed
commit and caches them for offline use.

Built output; the source lives in the private Spellforge repository (`web/`).
For personal, non-commercial use.
