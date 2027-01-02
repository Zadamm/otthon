# Initial system architecture

Decision record for OT-3.

## Decision

Build Otthon as a **Progressive Web App (PWA)** served by a single app on a
**Raspberry Pi** in the home. The same web app serves Android phones (installed
to the home screen) and a larger desktop/tablet interface.

- **Client:** responsive web UI, installable PWA. A service worker caches the app
  shell; IndexedDB caches task data and queues changes while offline (Version 1
  requirement). Per-person preferences (sizing, visible features) are stored
  per user on the server and cached on the device.
- **Server:** one small backend process on the Pi, run in Docker Compose (or
  systemd), exposing an HTTP API and serving the web UI.
- **Storage:** SQLite on the Pi (single file, WAL mode). Adequate for two users;
  no separate database service to run.
- **Sync:** the server is the source of truth. Devices send queued changes when
  reachable; conflicts are resolved last-write-wins per field, which is
  acceptable for two users.

## Alternatives considered

| Option | Pros | Cons | Verdict |
| --- | --- | --- | --- |
| PWA (chosen) | One codebase for phone and large screen; updates by deploying to the Pi; no app store; offline via service worker | Less native integration; reliable notifications are harder (not needed in Version 1) | Chosen |
| Native Android (Kotlin/Compose) | Best native feel, notifications, widgets | Separate web UI still needed; APK distribution and updates to manage; more work | Revisit if PWA limits bite |
| Cross-platform (Flutter/React Native) | Shared code across mobile/web | Heavier toolchain; web output weaker than a true web app | Rejected for now |
| Cloud hosting | Reachable anywhere, managed | Ongoing cost, personal data off-premises, automation exposure | Rejected |

## Deployment

- Raspberry Pi 4/5 with SSD or good SD card, wired Ethernet, static DHCP
  lease, and a local name (e.g. `otthon.local`).
- HTTPS is required for PWA install and service workers. Use a local CA or a
  Tailscale/Caddy-issued certificate for the Pi hostname.
- **Network access:** home Wi-Fi by default. Remote access only through a
  private VPN (Tailscale/WireGuard); nothing is exposed to the public internet.
- **Updates:** pull a new container image/tag (or `git pull` + rebuild) on the Pi
  and restart. Clients receive the new app through the service worker on next
  open. Keep the previous image for rollback. Run database migrations on start
  after taking a backup.

## Authentication and data access

- No username/password (Version 1). Each phone is a **paired device**: the
  admin generates a one-time pairing link/QR on the Pi, and the device stores a
  long-lived token in the browser, tied to one of the two people.
- Tokens can be revoked individually on the server.
- Access is limited to the home network or VPN. Data is visible per person
  (personal) or to both (shared).
- Household automation controls (later) require an additional explicit
  permission and are not part of the first release.

## Backup and recovery assumptions

- Nightly consistent SQLite backup (`sqlite3 .backup`) to a separate USB drive,
  retaining e.g. 7 daily and 4 weekly copies.
- Periodic encrypted copy off-site (cloud storage or another machine).
- Recovery: reinstall OS, deploy the container, restore the latest backup file,
  re-pair devices if tokens were lost. Target: restore within an hour.
- Phones hold only a cache plus queued changes; losing a phone loses nothing
  already synced. Restore-from-backup should be tested periodically.
- Accepted risk: up to one day of data loss between backups; unsynced offline
  changes are lost if a device is wiped.

## Scope

AI-assisted input and home automation are **not required** for the first
release. The architecture leaves room for them later (additional server
modules behind the same API).

## Open questions

- Backend language/framework.
- Certificate approach for HTTPS on the local network.
- Whether notifications later justify a native wrapper (e.g. Capacitor/TWA).
