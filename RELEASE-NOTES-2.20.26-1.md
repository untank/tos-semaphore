# Semaphore UI 2.20.26.1 for TOS 7

TOS 7 Docker application package (four files) for
[Semaphore UI](https://github.com/semaphoreui/semaphore). Upstream Semaphore
UI is updated to **v2.20.26**.

## Changes

- Upgraded the upstream image from `semaphoreui/semaphore:v2.20.24` to the
  latest `semaphoreui/semaphore:v2.20.26` to include upstream fixes.
- The random administrator password generated on first start is stored only
  in `DockerAppData/semaphore/config/admin_password` with mode `0600` and is
  no longer printed to the container log. The access-key encryption secret is
  stored only in `DockerAppData/semaphore/config/access_key_encryption` with
  mode `0600`.
- Added `PRIVACY.md` covering data storage, retention, user rights, security
  measures, third-party services and the deletion channel. `config.ini.help`
  now points to it.
- Added license and third-party component notices for Semaphore UI (MIT) and
  the components bundled in the container image.
- Confirmed the package declares `relation: ["docker", "DockerEngine"]`,
  top-level `x-app-meta`, absolute data paths and the `18096:3000` port
  mapping; no telemetry is sent by the package.

## Assets

| Architecture | File | SHA-256 |
|---|---|---|
| x86_64 | `semaphore_x86_64.tar.gz` | `4552a5c75af1176b116856db49ec288c670701a40a5ddfb84596bc6b18157bb0` |
| aarch64 | `semaphore_aarch64.tar.gz` | `b3dc25554f1062df0c5f4ff46743d26978b73323c514b39f82f91fc69b24389f` |

## Details

- Upstream image: `semaphoreui/semaphore:v2.20.26` (`linux/amd64`,
  `linux/arm64`)
- `application_type`: `docker`; `compose_project`: `semaphore`; `depend`: `["DockerEngine"]`; `relation`: `["docker", "DockerEngine"]`
- Web UI: host `18096` → container `3000`, plain HTTP
- Container user: `1001:1001` (non-root)
- Config/secrets: `/Volume1/DockerAppData/semaphore/config` → `/var/lib/semaphore`
- SQLite database: `/Volume1/DockerAppData/semaphore/db` → `/var/lib/database`
- First open: log in as `admin` with the password from
  `DockerAppData/semaphore/config/admin_password`, then change it.

## Validation

- x86_64: full direct Docker Compose lifecycle on a TOS 7.1 test environment
  with data directories owned by UID/GID `1001:1001` (matching App Center
  ownership): cold start became healthy, the web UI returned HTTP 200 with the
  Semaphore dashboard, the process ran as UID 1001, the generated admin
  password was not present in the container logs, the password and access-key
  secret were mode `0600`, and both secrets plus the SQLite database survived
  stop/start and `down`/recreate.
- aarch64: build and static validation only; no ARM hardware was available.

## Privacy

See [PRIVACY.md](PRIVACY.md) for data storage, retention, user rights, security
measures, third-party services and the deletion channel.

## License

Upstream Semaphore UI is licensed under the **MIT** License. Source:
<https://github.com/semaphoreui/semaphore>. The full license text is included in
this repository as `LICENSE`. This package distributes only the TOS integration
files and does not modify the upstream application.
