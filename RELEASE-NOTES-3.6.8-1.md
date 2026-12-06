# Reposilite 3.6.8-1 for TOS 7

TOS 7 Docker application package (four files) for
[Reposilite](https://github.com/dzikoysk/reposilite), a lightweight,
open-source Maven repository manager.

## Assets

| Architecture | File | SHA-256 |
|---|---|---|
| x86_64 | `reposilite_x86_64.tar.gz` | `7cf9046e45726676c895c42f1d933b13e5c74e77fbe71a11ea350f916571171b` |
| aarch64 | `reposilite_aarch64.tar.gz` | `326429bc4088482a2c7e6a239a913916af734f0b427c358ff24680a591c006c3` |

## Details

- Upstream image: `dzikoysk/reposilite:3.6.8` (Docker Hub, `linux/amd64` and
  `linux/arm64`), manifest list digest
  `sha256:89c331f3b0655fe8cb2825f524e433cb8f772f7683fc6f3c2ab32dcd90bcebd0`
- `application_type`: `docker`; `compose_project`: `reposilite`; `depend`: `["DockerEngine"]`
- Web UI: host `18104` → container `8080`
- Container user: `1000:1000` (non-root, as set by the package)
- Repository data: `/Volume1/DockerAppData/reposilite/data` → `/app/data`
- Startup overrides the upstream log location to `/app/data` because
  `/var/log/reposilite` is not writable by a non-root process.
- On first start a random management token is generated and written to
  `data/initial_admin_password` (mode 0600). Sign in as `admin`, then run
  `token-generate admin m` in the Console to create a permanent token.
  Deleting `initial_admin_password` and restarting disables the bootstrap
  token; the `.bootstrap_initialized` marker prevents regeneration.

## Validation

- x86_64: TOS 7.1.0498-beta, App Center 1.1.0012. Direct `docker compose`
  validation with the exact asset above: cold start became healthy, web UI
  returned HTTP 200, the health endpoint returned 200, the process ran as
  UID/GID 1000, the bootstrap token authenticated, a persistent manager token
  was created, a Maven artifact was uploaded and read back, stop/start and
  container removal/recreation preserved the artifact, persistent token and
  bootstrap password hash, and deleting `initial_admin_password` plus a restart
  left only the persistent token active (bootstrap login returned 401). Test
  container, image and data were removed afterwards. No privileged mode, host
  network or root process was used.
- aarch64: build and static validation only; no ARM hardware was available.

## License

Upstream Reposilite is licensed under **Apache-2.0**. Source:
<https://github.com/dzikoysk/reposilite>. The full license text is included in
this repository as `LICENSE`. This package distributes only the TOS
integration files and does not modify the upstream application.
