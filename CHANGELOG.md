# Changelog

All notable changes to the Kubuno Docker distribution are documented here.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this repository follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- **Shared demo accounts survive the hourly cleanup.** `demo-cleanup.sh` accepts `KEEP_EMAIL_SUFFIX`: an account whose email ends with it is never deleted, whatever its age.
- **Demo mode and egress firewall for the public demo.** `docker-compose.demo.yml` sets `KV__SERVER__DEMO_MODE=true`, which makes the core refuse every external connection and hands `KUBUNO_DEMO_MODE=1` to each module (see `DEMO.md`). `install-demo.sh --egress-firewall` adds a per-user ufw egress block for the demo user (loopback restricted to DNS and the app port, private and VPN ranges and the host's own addresses rejected, only TCP 80/443 allowed out), and `DEMO-EXTERNAL-INVENTORY.md` lists, per module, every feature that reaches an external service.

### Changed

- **The demo administrator password is random.** `install-demo.sh` no longer sets the public password `kubuno`: it draws a random password, keeps it in `.env` and in a mode 600 file read only by `demo-cleanup.sh` (`KUBUNO_ADMIN_PASSWORD_FILE`), and never prints it. `demo-cleanup.sh` no longer falls back to a default password.
- **The image builds components in either repository layout.** A component organised by platform (its server in
  `server/`, its web frontend in `web/`, as drive is since October 2026) is built from those folders; the others
  keep building from their root and `frontend/`. The installed layout in the image does not change.

### Fixed

- **The image builds again.** The build context dropped every `dist/` folder, including the two the core commits and runs during its web build (`views-compiler`, `views-migrate`), so the core frontend failed with `Cannot find module .../dist/tsc.js`. Those two are now kept.
- **The image pins the core at its release tag.** The version manifest could pin the core to a crate tag such as `vectors-v0.1.0` instead of `v0.1.16`; only `v<x.y.z>` tags are now considered.
- **Identical files on every OS.** The repository now pins line endings to LF
  (`.gitattributes`), so a checkout on Windows no longer turns scripts,
  manifests or sources into CRLF, and what is built or packaged from it is the
  same whichever OS checks it out.

- **The image builds with the speech-to-text module in it.** Adding that module
  to the image surfaced a build dependency the image lacked: the module
  generates its bindings with a tool that loads `libclang` at build time, which
  the hosted runners provide but this image did not. The failure could only ever
  appear here, never in the module's own build.
- **A module without a user interface no longer breaks the image.** The
  assembly script assumed every module ships one and stopped on the first
  that does not. Speech-to-text has no screen, which is legitimate, so the
  interface step is now skipped for such a module instead of failing.


### Fixed

- **The published image now really contains every module it advertises.** The
  all-in-one image built and pushed for a release was missing `stt`: it shipped
  21 modules while the manifest and the Dockerfile both announced 22. The module
  list existed in three places, and the one the build actually used - a copy
  hardcoded in the release workflow - had not been updated. The workflow now
  derives the list from `VERSIONS`, the manifest that already records which tag
  of each component the image contains, so a component pinned there can no
  longer be left out of the image that claims to ship it.


### Changed

- **The README now opens with the Kubuno logo.** The public README on GitHub
  shows the Kubuno crest at the top of the page. The image ships in-repo, under
  `.github/logo.svg`, so it renders even when the repo is browsed offline.


### Security

- **The Compose deployment no longer ships a default administrator password.**
  `KUBUNO_ADMIN_PASSWORD` fell back to `kubuno` when unset - a password written
  in a public repository, and therefore known to anyone who could reach the port
  before the owner did. It also quietly cancelled the server's own rule: given no
  password, the server draws a random one, writes it to
  `/var/lib/kubuno/initial-admin-password` (readable by the service account
  alone) and demands a change at first login. Because the fallback always
  supplied a value, that rule could never apply to a Docker install. The
  variable now defaults to empty, which the server reads as "not set", so a
  Docker deployment behaves like every other one. The public demo is unaffected:
  it sets the password explicitly.
