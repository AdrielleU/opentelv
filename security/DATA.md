# Data classification and flow (rules 4.1–4.7)

Reviewed: 2026-12-05

All personal data stays on the user's computer and TV; the project receives only what the user sends in a PR.

| Data | Class | Comes from | Stored in | Who can access (15.3) | Retention (21.4) |
|---|---|---|---|---|---|
| TV backups (installed apps, settings) | internal | `opentelv/backup.sh` | `backups/` on the user's computer (git-ignored) | the user | until the user deletes them |
| Session reports and logs | internal | the scripts | `report/`, `*.log` (git-ignored) | the user | until deleted |
| WireGuard config (private key) | secret | the user | user's computer; on the TV `/sdcard/Download` only during import | the user | TV copy deleted on exit |
| Launcher signing key | secret | maintainer | `launcher/release.keystore` (git-ignored) | maintainer | permanent |
| Device catalog entries | public | `scripts/contribute.sh` + PR | git (`catalog/`) | everyone | git history |
| Package lists, blocklists, settings lists | public | maintainers / upstream | git (`data/`) | everyone | git history |

## Encryption per data store (rules 14.1–14.12)
| Store | At rest | In transit | In backup | Keys held by |
|---|---|---|---|---|
| User's computer (`backups/`, `report/`, WireGuard file) | the user's disk | — | the user's | the user |
| Computer ↔ TV | — | ADB over the local network (ADB key pairing, not TLS) | — | ADB key on the computer |
| Downloads (APKs, blocklists) | — | TLS + SHA-256 check for APKs | — | — |
| GitHub repo and releases | GitHub-managed | TLS | GitHub | GitHub |

## Third-party services that receive data (rules 20.2, 20.3)
| Service | Data it receives | Agreement (SOC 2 report / BAA / DPA) |
|---|---|---|
| GitHub | catalog entries and GitHub name the user chooses to submit | GitHub terms |
| APK and blocklist sources | download requests only (user's IP) | — |

Classes: public · internal · confidential · PHI/PII.

## Rules for this project
- Backups, reports, configs and keystores never enter git (`.gitignore`).
- `scripts/contribute.sh` only writes a catalog file locally and prints the PR steps; nothing is sent until the user opens a PR.
