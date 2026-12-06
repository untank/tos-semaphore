# Semaphore UI for TOS 7 · Docker application

TOS 7 Docker application package for [Semaphore UI](https://github.com/semaphoreui/semaphore)
(package version `2.20.24-1`). App Center installs it through DockerEngine and
runs the upstream `semaphoreui/semaphore:v2.20.24` image.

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
- `depend`: `["DockerEngine"]`
- Web UI: `x-app-meta.web` port `18096`, protocol `http`
- Web: host `18096` → container `3000`
- Config/secrets: `/Volume1/DockerAppData/semaphore/config` → `/var/lib/semaphore`
- SQLite database: `/Volume1/DockerAppData/semaphore/db` → `/var/lib/database`
- Container user: `1001:1001` (non-root)

## Non-root implementation

The upstream image already runs as UID 1001. This package configures SQLite
through the image's `server-wrapper` and starts it directly as `1001:1001`. At
startup it generates and persists an initial admin password and an access-key
encryption secret under `/var/lib/semaphore`; nothing is hardcoded in the
compose file.

## First start

```bash
sudo mkdir -p /Volume1/DockerAppData/semaphore/config \
              /Volume1/DockerAppData/semaphore/db
sudo chown -R 1001:1001 /Volume1/DockerAppData/semaphore
```

The first start creates the administrator account:

- username: `admin`
- password: generated and stored in
  `/Volume1/DockerAppData/semaphore/config/admin_password` (also printed once
  to the container log)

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

Docker applications are installed by App Center from the online package; the
local `/app/install/manual` path does not support Docker applications. For
local functional validation, extract the package and run `docker compose up -d`.

## Validation

- x86_64: validated on TOS 7.1.0498-beta / App Center 1.1.0012 with the final
  package SHA-256; cold start and restart both healthy, web UI returns HTTP 200,
  the process runs as UID 1001, and the admin password/access-key/SQLite files
  persist across restart.
- aarch64: build and static validation only; no ARM hardware was available.

## Notes

- The web UI is plain HTTP. Use a TLS-terminating reverse proxy before exposing
  it to the internet.
- Runners, Ansible/Terraform execution and outbound repository access are
  configured inside Semaphore; this package only provides the server.
- Back up the `config` and `db` directories together; losing
  `access_key_encryption` makes stored secrets unreadable.

## License

Upstream Semaphore is licensed under **MIT**. Source:
<https://github.com/semaphoreui/semaphore>. This package distributes only the
TOS integration files and does not modify the upstream application.
