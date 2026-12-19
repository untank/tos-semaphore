# Semaphore UI Privacy Policy

Effective date: 2026-12-19

This privacy policy describes the TOS 7 application package **Semaphore UI**
(`semaphore`). It covers the integration files in this repository and the
container configuration they deploy. Semaphore UI itself is an upstream
open-source project; its own documentation and privacy practices also apply.

## 1. Scope

The application package runs Semaphore UI in one non-root container as
UID/GID `1001:1001` with an embedded SQLite database. The package itself does
not operate a remote service, does not include analytics or telemetry, and
does not send application data to the publisher or to TerraMaster.

## 2. Data stored by the application

Semaphore stores the following data in the application data directories on the
NAS:

- `/Volume1/DockerAppData/semaphore/config`: the randomly generated initial
  administrator password (`admin_password`, mode `0600`), the access-key
  encryption secret (`access_key_encryption`, mode `0600`) and any additional
  configuration files;
- `/Volume1/DockerAppData/semaphore/db`: the SQLite database
  (`database.sqlite`) with users, projects, repositories, inventories,
  templates, environments, task history, audit records and encrypted secrets;
- container logs managed by Docker with the configured `json-file` rotation
  (`max-size=10m`, `max-file=3`). The generated administrator password is not
  written to the logs.

The data stays on the NAS. It is not uploaded to the publisher.

## 3. Retention

Data is retained until the user deletes it. The application does not apply an
automatic retention period and does not create backups outside the data
directory. Backups are the user's responsibility.

## 4. User rights and deletion channel

The user can:

- manage and delete projects, repositories, inventories, templates,
  environments, secrets and task history through the Semaphore web UI;
- change the administrator password and manage users through the web UI;
- correct or delete data by editing the data directories;
- delete all application data by removing
  `/Volume1/DockerAppData/semaphore`, or by uninstalling the application with
  the data-removal option.

A normal uninstall (`clean=false`) intentionally retains the data directory so
that configuration and the database survive uninstall and reinstall. To remove
everything, choose the data-removal option during uninstall or remove
`/Volume1/DockerAppData/semaphore` manually.

To request information about this policy, open an issue at:

<https://github.com/untank/tos-semaphore/issues>

## 5. Security measures

- The container runs as UID/GID `1001:1001`, not as root, with
  `no-new-privileges` enabled.
- The container does not use privileged mode or host networking.
- A random administrator password and a random access-key encryption secret are
  generated on first start and stored with mode `0600`. The password is not
  printed to the container log.
- The SQLite database and configuration files are owned by the container user.
- Container logs are rotated to limit disk usage.
- The web UI is plain HTTP on host port `18096`. Use a TLS-terminating reverse
  proxy before exposing it to untrusted networks, and change the initial
  administrator password immediately after the first login.
- The user is responsible for the administrator password, repository
  credentials, inventory credentials and secrets stored in Semaphore.

## 6. Third-party services and API disclosure

The package itself does not call third-party APIs by default and does not send
telemetry. The following interactions can occur when DockerEngine installs the
package or when the user configures Semaphore features:

| Service / endpoint | When it is contacted | Data sent | Destination / region |
|---|---|---|---|
| Docker Hub: `registry-1.docker.io`, `auth.docker.io`, `production.cloudflare.docker.com` | Container image pull when the package is installed or recreated by DockerEngine | Standard registry request metadata (for example IP address, user agent and requested image tag) | Docker Hub infrastructure and global CDN; region depends on the user's network |
| Git repositories and URLs configured by the user in repositories, playbooks or task templates | When a task or repository sync runs | Repository URLs, credentials configured by the user, and task output or files defined by the user | The repository or URL configure by the user, in that service's hosting region |
| Runners or agents configured by the user | When the server dispatches a task to a remote runner | Task data, inventory and environment data defined by the user, and runner authentication data | The runner address configured by the user |
| LDAP, OpenID Connect or other authentication providers configured by the user | When a user logs in or the server synchronizes users | Login identifiers, user attributes and authentication data defined by the configuration | The identity provider endpoint configured by the user |
| SMTP servers and notification integrations configured by the user | When the user sends an email or notification | Recipient addresses, subject, message content and credentials configured by the user | The mail or notification endpoint configured by the user |
| Container registries or package mirrors contacted by tasks | When a user task runs commands such as package or image pulls | Credentials and request metadata defined by the task | The registry or mirror configured by the task |

No data is sent to the publisher. The package does not sell, rent or share
application data.

## 7. Data sharing

The package does not sell, rent, or share application data. Data is shared only
with infrastructure the user configures, such as Git repositories, runners,
identity providers, mail servers or task destinations.

## 8. Changes to this policy

Material changes will be published in this repository and noted in the
application release notes.

## 9. License notices and attribution

- Semaphore UI is licensed under the MIT License. Source:
  <https://github.com/semaphoreui/semaphore>
- The full MIT license text is included in this repository as `LICENSE`.
- The TOS integration files in this repository are licensed under the MIT
  License.
- The container image includes system libraries, Ansible, Terraform, task
  runtimes and other third-party components under their respective licenses.
- Semaphore and the Semaphore name and logo remain subject to the upstream
  project's terms. This package is an independent integration and is not
  affiliated with or endorsed by the upstream project.
- This repository distributes only the TOS integration files (compose and
  metadata) and does not modify the upstream application.

## 10. Contact

Publisher: Lesmor

Issues and privacy questions:

<https://github.com/untank/tos-semaphore/issues>
