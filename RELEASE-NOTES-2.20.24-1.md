# Semaphore UI 2.20.24-1 for TOS 7

TOS 7 Docker application package (four files) for [Semaphore UI](https://github.com/semaphoreui/semaphore),
an open-source CI/CD and infrastructure automation platform.

## Assets

| Architecture | File | SHA-256 |
|---|---|---|
| x86_64 | `semaphore_x86_64.tar.gz` | `d6b3435cad73e5df2184ef13c0de1fdc062a81d6d95d11e2e0a9bef743669ac1` |
| aarch64 | `semaphore_aarch64.tar.gz` | `d966d32da21e1779f64a7162d99e28ee6c08142d3a62e937c151da5eecf92725` |

## Details

- Upstream image: `semaphoreui/semaphore:v2.20.24` (`linux/amd64`, `linux/arm64`)
- `application_type`: `docker`; `compose_project`: `semaphore`; `depend`: `["DockerEngine"]`
- Web UI: host `18096` → container `3000`
- Container user: `1001:1001` (non-root)
- Config/secrets: `/Volume1/DockerAppData/semaphore/config` → `/var/lib/semaphore`
- SQLite database: `/Volume1/DockerAppData/semaphore/db` → `/var/lib/database`
- Features: Ansible/Terraform/Bash/PowerShell tasks, templates, environments,
  inventories, secrets, scheduled/manual runs, runners, LDAP, RBAC and audit.

## Non-root and first start

The upstream image already runs as UID 1001. This package configures SQLite via
the image's `server-wrapper` and starts it as `1001:1001`. At startup it
generates and persists:

- an initial admin password in
  `/Volume1/DockerAppData/semaphore/config/admin_password` (also printed once to
  the container log);
- an access-key encryption secret in the same directory.

Log in as `admin` and change the password immediately. `SEMAPHORE_WEB_ROOT` is
auto-detected as `http://<NAS-LAN-IP>:18096`.

## Validation

- x86_64: TOS 7.1.0498-beta, App Center 1.1.0012. Direct `docker compose`
  validation with the package above: cold start and restart both healthy, web
  UI HTTP 200, process running as UID 1001, and the admin password/access-key/
  SQLite files persisted across restart.
- aarch64: build and static validation only; no ARM hardware was available.

## Notes

- The web UI is plain HTTP. Use a TLS-terminating reverse proxy before exposing
  it to the internet.
- Back up the `config` and `db` directories together. Losing
  `access_key_encryption` makes stored secrets unreadable.
- Runners, Ansible/Terraform execution and repository access are configured
  inside Semaphore; this package only provides the server.

## License

Upstream Semaphore is licensed under **MIT**. Source:
<https://github.com/semaphoreui/semaphore>. This package distributes only the
TOS integration files and does not modify the upstream application.
