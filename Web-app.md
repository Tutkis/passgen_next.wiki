# Web app and offline mode

The app lives on branch `main` and is published by GitHub Pages at
[tutkis.github.io/passgen_next](https://tutkis.github.io/passgen_next/).

## Install

Open the site and choose “Install app” / “Add to Home Screen”. The manifest
declares standalone display, the horse icon and both maskable and regular
variants.

## Offline

`sw.js` caches the shell (`index.html`, `app.js`, `styles.css`, manifest, icons)
on install and serves resources network-first with a cache fallback, so an
update is picked up on the next visit and the app still opens with the network
switched off.

The cache name carries a version (`passgen-v5`); bumping it on release drops
the old files on activation.

## Interface

- Three languages (ru / en / zh), remembered in `localStorage`.
- Light and dark themes; the theme toggle overrides `prefers-color-scheme`.
- Character groups as checkboxes, custom set, length presets, copy button.
- Modes: random, consonant+vowel, Russian syllables, pinyin syllables and a
  dictionary word passphrase; the same capitals rule in the syllable and word
  modes.
- Strength estimate in bits — per mode, by tokens rather than letters — plus a
  “min bits” field that fits the length or the word count to the target.

No request ever leaves the page: everything runs in the tab, randomness comes
from `crypto.getRandomValues`.
