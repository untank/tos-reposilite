# Reposilite for TOS 7 · Docker application

TOS 7 Docker application package for [Reposilite](https://github.com/dzikoysk/reposilite)
(package version `3.6.8-1`). App Center installs it through DockerEngine and
runs the upstream `dzikoysk/reposilite:3.6.8` image.

Reposilite is a lightweight, open-source Maven repository manager. It hosts
releases, snapshots and private artifacts, supports Maven, Gradle, SBT and
other build tools, and stores data locally in an embedded SQLite database.
It runs as a single non-root container and needs no external database.

## Package

```text
reposilite_<arch>.tar.gz
├── config.ini
├── reposilite.lang
├── reposilite.svg
└── docker-compose.yml
```

- `application_type`: `docker`
- `compose_project`: `reposilite`
- `depend`: `["DockerEngine"]`
- Web UI: `x-app-meta.web` port `18104`, protocol `http`
- Web: host `18104` → container `8080`
- Repository data: `/Volume1/DockerAppData/reposilite/data` → `/app/data`
- Container user: `1000:1000` (non-root)

## First start

For a direct `docker compose` test, create the data directory and give it to
UID/GID 1000 first:

```bash
sudo mkdir -p /Volume1/DockerAppData/reposilite/data
sudo chown -R 1000:1000 /Volume1/DockerAppData/reposilite
```

App Center resolves the container user and applies the same ownership during
installation, so no manual step is normally required there.

On the first start the package generates a random management token and writes
it to `data/initial_admin_password` (mode 0600). Open
`http://<NAS>:18104`, sign in with user name `admin` and that password, then
create a permanent token in the Console:

```text
token-generate admin m
```

Copy the generated secret. To disable the bootstrap token afterwards, delete
`data/initial_admin_password` and restart the container; the marker file
`.bootstrap_initialized` prevents it from being regenerated.

## Validation

- x86_64: validated on TOS 7.1.0498-beta / App Center 1.1.0012 with the final
  package SHA-256, using direct `docker compose` deployment (App Center manual
  install does not support Docker applications). Cold start became healthy, the
  web UI returned HTTP 200, the process ran as UID 1000, the data directory was
  writable, and repository data plus the bootstrap marker persisted across
  stop/start and container removal/recreation.
- aarch64: build and static validation only; no ARM hardware was available.

## Notes

- The Web UI is plain HTTP. Put it behind a TLS-terminating reverse proxy before
  exposing it to the internet.
- No external database, Redis or object storage is used.
- Back up `DockerAppData/reposilite/data` to back up all repositories, tokens
  and configuration.
- This package distributes the unmodified upstream image and only the TOS
  integration files.

## Build

```bash
./build.sh x86_64
./build.sh aarch64
```

## License

Upstream Reposilite is licensed under **Apache-2.0**. The full license text is
in `LICENSE`; the corresponding source is
<https://github.com/dzikoysk/reposilite>. This repository distributes only the
TOS integration files (compose/config metadata) and does not modify the
upstream application.
