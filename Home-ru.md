# passgen — генератор паролей

Офлайн-генератор паролей в трёх видах с одним алгоритмом:

| Вид | Где | Как запустить |
|---|---|---|
| Веб-приложение / PWA | ветка [`main`](https://github.com/tutkis/passgen_next/tree/main) | [tutkis.github.io/passgen_next](https://tutkis.github.io/passgen_next/) — ставится приложением, работает офлайн |
| Python-CLI | ветка [`clip`](https://github.com/tutkis/passgen_next/tree/clip) | `python passgen_cli.py` |
| Rust-CLI | ветка [`clir`](https://github.com/tutkis/passgen_next/tree/clir) | статические бинарники в [Releases](https://github.com/tutkis/passgen_next/releases) |

Ничего никуда не отправляется: без аккаунтов, аналитики и сетевых запросов.

## Режимы

| Режим | Пример | Идея |
|---|---|---|
| `cv` | `QyfuKahuvoh~624` | пары «согласная+гласная», спецсимвол, три цифры; заглавные — 1-й символ и 1–2 нечётных позиции |
| `ru` | `Tylyuwecopa!293` | русские слоги латиницей («ка-ро-ве» → `karove`) |
| `zh` | `Huofeijuanzh<004` | слоги пиньинь («чжун-го» → `zhongguo`) |
| `words` | `Slate-Dude-Clock-Bask-Tray-Wheat?928` | фраза из словаря: 6 слов, спецсимвол, три цифры; заглавные в начале слов |
| `random` | `GVt:b./8]2-=zX<G>04Z` | N независимых символов, по одному из каждой включённой группы |

Любым режимом можно управлять через целевую стойкость: `-b 80` в CLI или поле
«мин. бит» в вебе подбирает длину — или число слов — под неё.

## Страницы

- [Режимы и стойкость](Modes)
- [Таблицы транслитерации](Transliteration)
- [Командная строка](CLI)
- [Веб-приложение и офлайн-режим](Web-app)
- [Безопасность](Security)
- [English](Home) · [中文版](Home-zh)

## Лицензия

MIT © 2026 Tutkis. Алгоритм `cv` повторяет оригинальный
[passgen.exe](https://github.com/realstealer/passgen).
