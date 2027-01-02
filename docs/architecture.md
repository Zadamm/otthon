# Initial system architecture

Decision record for OT-3.

## Decision

Build Otthon as a Progressive Web App (PWA). Run one application on a
Raspberry Pi at home. The application serves Android phones and larger
screens.

- **Client:** A responsive PWA with an app icon on the home screen. Cache the
  app shell and task data. Queue changes when the server is unavailable.
  Store per-person preferences on the server.
- **Server:** One backend process serves the API and web UI. Run it with Docker
  Compose.
- **Backend:** Java 21 with Spring Boot. Use Gradle for dependency management.
  Use Flyway for database migrations.
- **Storage:** SQLite in WAL mode. It is sufficient for two users. Do not run
  a separate database service.
- **Sync:** The server is the source of truth. Each queued mutation has an
  operation ID and the expected server revision. The server applies each
  operation once. A stale mutation returns a conflict. The client reloads the
  latest data and asks the user to resolve the change.

## Development quality

- Write unit tests for application rules and small components.
- Write integration tests for the Spring API and SQLite interactions.
- Write end-to-end tests for important user journeys in a browser.
- Use one Gradle task to run unit and integration tests. Keep end-to-end tests
  in the same build.
- Use Checkstyle for Java lint rules. Use a formatter such as Spotless for Java
  and web files. Fail the build when lint or formatting checks fail.
- Use Dependabot for dependency updates. Add GitHub code scanning and dependency
  review. Add an additional dependency vulnerability scan, such as OWASP
  Dependency-Check, and a container image scan.
- Run all tests, lint, formatting, and vulnerability checks on every pull
  request. Require a successful pull request check before merge.
- Add Playwright for browser end-to-end tests.

## Alternatives considered

| Option | Pros | Cons | Verdict |
| --- | --- | --- | --- |
| PWA | One codebase. Simple deployment. No app store. | Less native integration. | Chosen |
| Native Android | Best native controls. Good notifications and widgets. | Separate web UI. APK distribution and updates. | Revisit if PWA limits are a problem |
| Cross-platform | One mobile codebase. | A heavier toolchain. The web result is weaker. | Rejected |
| Cloud hosting | Remote access is managed. | It adds cost and exposes personal data. | Rejected |

## Deployment

- Use a Raspberry Pi 4 or 5. Use an SSD. Prefer a wired Ethernet connection.
  Give the Pi a stable Tailscale name and address.
- Use HTTPS. Get the certificate from Tailscale. Use Tailscale for private
  network access. Do not expose the Pi to the public internet.
- Pull a known container image tag. Back up SQLite. Start new migrations only
  after the backup succeeds.
- Make migrations backward-compatible with the previous API. Include the API
  and app version in queued writes. Do not send a write from an incompatible
  app version.
- Keep the previous container image. Roll back an application and migrations
  only when the migration supports rollback. Otherwise, restore SQLite and the
  previous container.

## Authentication and data access

- Version 1 does not use a username or password.
- The administrator creates a pairing link or QR code for one person. The link
  expires after 10 minutes and can be used once.
- After pairing, the server gives the browser a secure, random, HttpOnly cookie.
  Use `Secure` and `SameSite=Strict`. The cookie identifies the person and can
  be revoked individually.
- Apply personal and shared data rules on the server. Do not trust the browser
  to enforce access.
- Household automation requires separate permission. It is not part of the
  first release.

## Backup and recovery assumptions

- Take a consistent SQLite backup every night using the SQLite CLI's `.backup`
  command, e.g. `sqlite3 /path/to/otthon.db ".backup '/usb/backup.db'"`.
  Store it on a separate USB drive.
- Keep 7 daily copies and 4 weekly copies. Make an encrypted copy on another
  machine or in encrypted cloud storage.
- For recovery, reinstall the OS, deploy the container, and restore the latest
  backup. Re-pair devices if their cookies are lost. Target: restore within one
  hour.
- Test restore periodically. Losing a phone does not lose synced data.
- Accept up to one day of data loss. A wiped phone can lose unsent queued
  changes.

## Scope

AI-assisted input and home automation are not required for the first release.
Use separate server modules for these features later.

## Open questions

- Decide whether notifications justify a native wrapper later.
