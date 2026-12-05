# Breakpoint Trainer

This repository holds the small text files that Breakpoint Trainer reads to check for updates and settings. It contains no code and no downloads.

Players don't need to do anything here. The trainer reads these files by itself.

## What the trainer does with these files

- When the game starts, and then every few minutes, the trainer downloads these files over HTTPS.
- It only downloads. It sends no information about you, your PC or your game.
- Every file is signed by the developer. The trainer ignores any file whose signature doesn't match, so a change made by anyone else has no effect.
- After a successful check, the trainer keeps working offline for 30 days.

## Files

| File | Purpose |
|---|---|
| `min-version` | The oldest trainer version that may run. Older versions ask you to update. |
| `update-reason` | The message shown on the "update required" screen. |
| `config` | Settings such as the latest version, the download page and options that are temporarily turned off. |
| `allowed-hashes` | Fingerprints (SHA-256) of every official trainer build. A build that isn't listed won't run. |
| `signatures` | The developer's signature for each file above. |

## Settings in `config`

| Setting | Meaning |
|---|---|
| `disabled` | `1` turns the trainer off for everyone, for example while a game update is checked. |
| `disabled-message` | The message shown while the trainer is turned off. |
| `blocked-versions` | Trainer versions that may no longer run, usually because of a serious bug. |
| `blocked-hashes` | Single builds that may no longer run. |
| `disable-features` | Options that are turned off for now. They stay visible in the menu, marked as turned off by the developer. |
| `latest-version` | The newest release. Older versions show "Update available". |
| `download-url` | The official download page. |

## Official downloads

Download Breakpoint Trainer only from the official page linked in `NOT UPLOADED YET`. Copies from other sites are not official builds and won't run.

Breakpoint Trainer is for offline and solo play only.
