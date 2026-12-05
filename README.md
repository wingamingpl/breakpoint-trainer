# Breakpoint Trainer

This repo holds the small text files that Breakpoint Trainer reads to check for updates and settings.
It contains no code and nothing private. Every file is signed, and the trainer ignores any file whose signature doesn't match.

**Don't edit these files on GitHub.** An edit made here breaks the file's signature, and the trainer ignores the file until it's signed again. Make every change with the Breakpoint Trainer control app, which validates, signs and uploads the files.

Download the trainer only from its official page. Copies from anywhere else are not official builds and won't run.

## Files

| File | Contents |
|---|---|
| `min-version` | First line is the oldest trainer version that may run, for example `1.0.0`. Older builds lock until the player updates. |
| `update-reason` | One line shown on the "update required" screen. |
| `config` | `key=value` settings, one per line. Lines starting with `#` are comments. |
| `allowed-hashes` | One SHA-256 fingerprint per line (64 lowercase hex characters), one line for each official `version.dll`. Lines are only ever added, never removed. |
| `signatures` | One line per file above: `<file name> <base64 signature>`. Written by the control app; never edit by hand. |

## Config keys

| Key | Meaning |
|---|---|
| `disabled` | `1` turns the trainer off for every player. `0` or missing: on. |
| `disabled-message` | Text shown while `disabled=1`. |
| `blocked-versions` | Trainer versions that may no longer run, comma separated, for example `1.0.0, 1.0.1`. |
| `blocked-hashes` | Fingerprints of single builds that may no longer run, comma separated. |
| `disable-features` | Option names from `menu.ini` to turn off, comma separated, for example `One-Hit Kills, Fly / Noclip`. |
| `latest-version` | Newest released version. Older builds show "Update available". |
| `download-url` | Download page shown to players. Must start with `https://www.nexusmods.com/`. |

Example `config`:

```
# Breakpoint Trainer config
disabled=0
latest-version=1.0.0
download-url=https://www.nexusmods.com/ghostreconbreakpoint/mods/0000
```

## How the trainer uses this repo

- It downloads the files from `raw.githubusercontent.com` over HTTPS when the game starts, then every 2 minutes (every 15 seconds while checks are failing).
- A file without a valid signature counts as missing. The trainer keeps the last signed settings it saw.
- After a successful check, the trainer works offline for 30 days.
- Changes reach players within a few minutes, because GitHub caches these files briefly.

## Repo settings

- Keep the repo public; the trainer reads it without a token.
- Branch protection on `main`: no force pushes, no deletion.
- Only the control app's fine-grained token (this repo only, *Contents: Read and write*, with an expiry date) writes here.
