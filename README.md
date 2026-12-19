# Semaphore UI for TOS 7 · Docker application

TOS 7 Docker application package for [Semaphore UI](https://github.com/semaphoreui/semaphore)
(package version `2.20.26.1`). App Center installs it through DockerEngine and
runs the upstream `semaphoreui/semaphore:v2.20.26` image.

Semaphore UI is an open-source CI/CD and infrastructure automation platform: a
web UI for Ansible, Terraform, Bash/PowerShell tasks, task templates,
environments, inventories, secrets and scheduled/manual runs, with runners,
LDAP, RBAC and audit logs.

## Package

```text
semaphore_<arch>.tar.gz
├── config.ini
├── semaphore.lang
├── semaphore.svg
└── docker-compose.yml
```

- `application_type`: `docker`
- `compose_project`: `semaphore`
- `depend`: `["DockerEngine"]`; `relation`: `["docker", "DockerEngine"]`
- Web UI: `x-app-meta.web` port `18096`, protocol `http`
- Web: host `18096` → container `3000`
- Config/secrets: `/Volume1/DockerAppData/semaphore/config` → `/var/lib/semaphore`
- SQLite database: `/Volume1/DockerAppData/semaphore/db` → `/var/lib/database`
- Container user: `1001:1001` (non-root)

## Security defaults

The upstream image already runs as UID 1001. This package configures SQLite
through the image's `server-wrapper` and starts it directly as `1001:1001`. At
startup it generates and persists:

- an initial admin password in
  `/Volume1/DockerAppData/semaphore/config/admin_password` with mode `0600`.
  The password is **not** printed to the container log.
- an access-key encryption secret in
  `/Volume1/DockerAppData/semaphore/config/access_key_encryption` with mode
  `0600`.

Nothing is hardcoded in the compose file. The container runs with
`no-new-privileges`, no privileged mode and no host networking; logs are
rotated. The web UI is plain HTTP on port `18096`, so use a TLS-terminating
reverse proxy before exposing it to untrusted networks.

## First start

```bash
sudo mkdir -p /Volume1/DockerAppData/semaphore/config \
              /Volume1/DockerAppData/semaphore/db
sudo chown -R 1001:1001 /Volume1/DockerAppData/semaphore
```

The first start creates the administrator account:

- username: `admin`
- password: read from
  `/Volume1/DockerAppData/semaphore/config/admin_password`

Change the password immediately after the first login. The SQLite database is
stored in `/Volume1/DockerAppData/semaphore/db/database.sqlite`; the access-key
encryption secret is in `/Volume1/DockerAppData/semaphore/config/access_key_encryption`.

`SEMAPHORE_WEB_ROOT` is auto-detected as `http://<NAS-LAN-IP>:18096` at startup.

## Build

```bash
./build.sh x86_64
./build.sh aarch64
```

## Install

Docker applications are installed by App Center from the online package; manual
installation of Docker applications is not supported. For local functional
validation, extract the package and run:

```bash
docker compose up -d
```

## Privacy

See [PRIVACY.md](PRIVACY.md) for data storage, retention, user rights, security
measures, third-party service disclosure and the deletion channel. The package
sends no telemetry and does not call third-party APIs unless the user configures
repositories, runners, identity providers, mail servers or tasks.

## Validation

- x86_64: direct Docker Compose validation with the exact final package:
  cold start became healthy, the web UI returned HTTP 200, the process ran as
  UID 1001, the generated admin password was not present in the container logs,
  and the admin password, access-key secret and SQLite database persisted
  across stop/start and `down`/recreate.
- aarch64: build and static validation only; no ARM hardware was available.

## Notes

- The web UI is plain HTTP. Use a TLS-terminating reverse proxy before exposing
  it to the internet.
- Runners, Ansible/Terraform execution and outbound repository access are
  configured inside Semaphore; this package only provides the server.
- Back up the `config` and `db` directories together; losing
  `access_key_encryption` makes stored secrets unreadable.

## License notices

- Semaphore UI is licensed under the MIT License. Upstream:
  <https://github.com/semaphoreui/semaphore>
- The full MIT license text is included in this repository as `LICENSE`.
- The TOS integration files in this repository are licensed under the MIT
  License.
- The container image includes system libraries, Ansible, Terraform, task
  runtimes and other third-party components under their respective licenses.
- Semaphore and the Semaphore name and logo remain subject to the upstream
  project's terms. This package is an independent integration.
