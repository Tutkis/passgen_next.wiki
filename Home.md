# passgen — password generator

Offline password generator in three shapes that share one algorithm:

| Shape | Where | How to run |
|---|---|---|
| Web app / PWA | branch [`main`](https://github.com/tutkis/passgen_next/tree/main) | [tutkis.github.io/passgen_next](https://tutkis.github.io/passgen_next/) — installable, works offline |
| Python CLI | branch [`clip`](https://github.com/tutkis/passgen_next/tree/clip) | `python passgen_cli.py` |
| Rust CLI | branch [`clir`](https://github.com/tutkis/passgen_next/tree/clir) | static binaries in [Releases](https://github.com/tutkis/passgen_next/releases) |

Nothing is sent anywhere: no accounts, no analytics, no network requests.

## Modes

| Mode | Example | Idea |
|---|---|---|
| `cv` | `QyfuKahuvoh~624` | consonant+vowel pairs, symbol, three digits; 1st character and 1–2 odd positions uppercase |
| `ru` | `Tylyuwecopa!293` | Russian syllables in Latin letters («ка-ро-ве» → `karove`) |
| `zh` | `Huofeijuanzh<004` | pinyin syllables («чжун-го» → `zhongguo`) |
| `words` | `Slate-Dude-Clock-Bask-Tray-Wheat?928` | dictionary passphrase: 6 words, symbol, three digits; capitals on word starts |
| `random` | `GVt:b./8]2-=zX<G>04Z` | N independent characters, at least one per enabled group |

Any mode can be driven by a target strength: `-b 80` (CLI) or the “min bits”
field (web) fits the length — or the word count — to reach it.

## Pages

- [Modes and strength](Modes)
- [Transliteration tables](Transliteration)
- [Command line](CLI)
- [Web app and offline mode](Web-app)
- [Security notes](Security)
- [Русская версия](Home-ru) · [中文版](Home-zh)

## License

MIT © 2026 Tutkis. The `cv` algorithm follows the original
[passgen.exe](https://github.com/realstealer/passgen).
