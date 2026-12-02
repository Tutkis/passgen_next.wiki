# Command line

Both CLIs accept the same options and produce the same distribution.

## Python

```bash
python passgen_cli.py -m ru -l 16 -n 5
python passgen_cli.py -m zh -l 16 -n 5
python passgen_cli.py -m random -l 20 --no-similar
python passgen_cli.py -m words -w 6
python passgen_cli.py -b 80 -m ru
python passgen_cli.py -s 42 --bits
```

Requires Python 3.10+, standard library only.

## Rust

```bash
passgen -m ru -l 16 -n 5
passgen -m zh -l 16 -n 5
passgen -m random -l 20 --bits -s 7
passgen -m words -w 6 -n 3
passgen -b 90 -m words
passgen --help --lang zh
```

Prebuilt static binaries (`passgen-windows-x86.exe`, `passgen-windows-x64.exe`,
`passgen-linux-x86`, `passgen-linux-x64`) are attached to every
[release](https://github.com/tutkis/passgen_next/releases), together with
`SHA256SUMS.txt`.

## Common options

| Flag | Meaning |
|---|---|
| `-m, --mode <cv\|ru\|zh\|words\|random>` | generation mode, default `cv` |
| `-l, --length <N>` | password length, default 15 |
| `-n, --count <K>` | number of passwords |
| `-w, --words <N>` | words in a passphrase, default 6 (`words` mode) |
| `-b, --min-bits <B>` | fit length or word count to reach at least `B` bits |
| `-c, --charset <CHARS>` | custom character set |
| `--lower/--upper/--digits/--symbols` | group toggles, `--no-…` disables |
| `--no-similar` | drop `0 O 1 l I` (and `l` from syllables) |
| `--no-repeat` | no repeated characters (`random` only) |
| `-s, --seed <S>` | reproducible output |
| `--bits` | strength estimate on stderr |
| `--lang <ru\|en\|zh>` | interface language |

## Exit codes

| Code | Meaning |
|---|---|
| 0 | success |
| 2 | bad arguments (e.g. an easy password shorter than 6 characters, a set without consonants, vowels or digits) |

Error messages and `--help` follow `--lang`.
