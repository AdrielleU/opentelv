# Threat model (rule 1.6) — keep it to one page; review when a new platform or install source is added

Reviewed: 2026-12-05

Bash scripts run on the user's computer that change a TV over ADB (shell user, no root, nothing in `/system`),
plus the OpenTelV home launcher APK. Reporting: `SECURITY.md` at the repo root.

## What we protect
- The user's TV: it must stay usable and every change must be undoable
- The user's WireGuard config (holds a private key) when VPN mode is set up
- The launcher signing key (`launcher/release.keystore`, git-ignored) and the APKs users install
- Device facts the user chooses to share through `scripts/contribute.sh`

## Entry points
- ADB over the network (TV port 5555) from the user's computer; the scripts in `scripts/` and `opentelv/`
- Downloaded APKs (SmartTube, personalDNSfilter, the launcher) and blocklists (`data/blocklists/sources.txt`)
- Pull requests (catalog entries, scripts); `.github/workflows/validate.yml`

## Trust boundaries
- User's computer → ADB → TV (`shell` user)
- GitHub releases / upstream sources → checksum check → TV

## Top threats and what stops them
| Threat | Mitigation | Rule |
|---|---|---|
| Tampered or swapped APK | SHA-256 checked before install (`scripts/youtube.sh`, `scripts/dnsfilter.sh`, `opentelv/home.sh`) | 5.x |
| Bricked or broken TV | `never-disable.txt` / `protected.txt` lists, `scripts/restore.sh`, `opentelv/backup.sh`, every step undoable | 19.x |
| WireGuard private key left on the TV | `opentelv/wg-import.sh` deletes the pushed copy on exit | 4.7 |
| Private device data committed | `.gitignore`: `backups/`, `report/`, `*.dumbtv`, `dumbtv.conf`, `launcher/*.keystore` | 2.7, 4.4 |
| Malicious pull request | review; CI validates the catalog and builds the launcher | 16.x |

## Open risks
Tracked privately in the company risk register while unfixed; security acknowledged them on 2026-12-05: R-OTV-01, R-OTV-02, R-OTV-03, R-OTV-04.
Details are not published until fixed (then they move to the changelog).
