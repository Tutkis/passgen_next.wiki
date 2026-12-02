# Modes and strength

All five modes share one character model: the set is split into lowercase,
uppercase, digits and “others”, and vowels (`AEIOUYaeiouy`) versus consonants
are told apart inside the letters.

## `cv` — as in the original passgen.exe

1. `pairs = (N - 4) // 2` pairs of consonant+vowel are drawn.
2. An odd remainder adds one more consonant.
3. One symbol from “others” (a consonant when there are none) and three digits
   are appended.
4. Everything is lowercased, then capitals are placed: the first character,
   one or two random letters on odd positions starting from the third, plus a
   random 0…N more, where N = (length − 16) / 4.

Minimum length 6. At 16 characters a password carries 2–3 capitals; at 24 the
extra count is random, so it carries 2–5. Example: `QyfuKahuvoh~624`.

## `ru` — Russian syllables

Syllables come from the table «consonant + vowel»: 20 consonants × 8 vowels.
The body is filled with whole syllables, the remainder of the length is used by
the last syllable prefix, then one symbol and three digits follow.

## `zh` — pinyin syllables

About 400 toneless pinyin syllables are used instead of the Russian table; the
tail is the same as in `ru`.

## `words` — dictionary passphrase

Six dictionary words by default (`-w`), joined with `-`, then one symbol and
three digits: `Slate-Dude-Clock-Bask-Tray-Wheat?928`. No word repeats inside a
passphrase. Two pools: the 1296-word EFF short list for `en`, and the 1024 most
frequent Russian words written with the same one-letter transliteration for
`ru`. Capitals follow the syllable rule on word boundaries — the first word,
one or two more, plus a random 0…N beyond 16 characters — and never appear in
the middle of a word.

## `random` — plain random

N independent characters from the whole enabled set. Exactly one character from
every enabled group is placed first, the rest is drawn freely, then the result
is shuffled. With `--no-repeat` characters are drawn without replacement.

## Strength estimate

`--bits` prints an estimate of the search space:

| Mode | Estimate |
|---|---|
| `random` | `length × log2(alphabet)`, or the falling factorial with `--no-repeat` |
| `cv` | pairs × log2(consonants × vowels) + specials + 3 digits |
| `ru` / `zh` | syllables × log2(syllable count) + special + 3 digits |
| `words` | words × log2(pool size) + special + 3 digits |

`-b/--min-bits <B>` turns the estimate around: the smallest length (or word
count, in `words`) that reaches `B` bits is found and used, and the achieved
estimate is printed. An explicit `-l` is ignored on that path.

Labels: `< 40` weak, `40–60` fair, `60–80` strong, `≥ 80` excellent.
