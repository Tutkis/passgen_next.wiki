# Web app and offline mode

The app lives on branch `main` and is published by GitHub Pages at
[tutkis.github.io/passgen_next](https://tutkis.github.io/passgen_next/).

## Install

The site is a PWA; installing only adds an icon and a window without browser
chrome, the generator itself runs in a normal tab too. The manifest declares
standalone display, the horse icon and both maskable and regular variants, and
the app shows an install icon in its own header whenever the browser reports
that installation is possible.

| Device | Browser | How to install |
|---|---|---|
| Windows | Chrome, Edge, Brave | install icon at the right of the address bar, or menu → *Cast, save and share* → *Install page as app* |
| Windows | Firefox | not supported — use a Chromium browser or a plain tab |
| macOS | Chrome, Edge, Brave | menu → *Cast, save and share* → *Install page as app…* |
| macOS | Safari 17+ | *File* → *Add to Dock* |
| Linux | Chrome, Chromium, Edge, Brave | install icon in the address bar, or menu → *Install passgen* |
| Android | Chrome, Edge, Samsung Internet | menu → *Add to Home screen* → *Install*, or the install icon in the app header |
| Android | Firefox | menu → *Add to Home screen* — a shortcut, it opens in the browser |
| iPhone / iPad | Safari | *Share* → *Add to Home Screen* (iOS installs PWAs from Safari only) |
| iPhone / iPad | Chrome, Firefox | not available on iOS |

Settings live in `localStorage`, so every browser and profile keeps its own copy,
and updates arrive by themselves: the next launch swaps in the new service
worker cache.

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
