# Security notes

## Where randomness comes from

| Where | Source |
|---|---|
| Web app | `crypto.getRandomValues` with rejection sampling |
| Python CLI | `random.SystemRandom`; `random.Random` when `--seed` is given |
| Rust CLI | `BCryptGenRandom` (Windows) or `/dev/urandom`; SplitMix64 with `--seed` |

Rejection sampling removes modulo bias: no character is more likely than another
just because the alphabet size is not a power of two.

## What the tools do not do

- No network access, no telemetry, no storage of generated passwords.
- The web app keeps only interface settings (language, theme, options) in
  `localStorage`.
- Nothing is written to disk by either CLI.

## Practical advice

- Use `random` with 16+ characters for accounts you care about.
- Use `cv`, `ru` or `zh` when the password has to survive being typed by hand;
  the trailing symbol and digits carry the strength.
- Never reuse a password; keep them in a password manager and enable 2FA.

## Verifying a download

```bash
sha256sum -c SHA256SUMS.txt --ignore-missing
```

The file is attached to every release.
