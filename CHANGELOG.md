# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [5.0.8] - 2026-12-23

### Changed

- Base image updated to `bfren/alpine-s6` [7.1.3](https://github.com/bfren/docker-alpine-s6/blob/v7.1.3/CHANGELOG.md),
  which includes `tzdata`, so setting `BF_TZ` no longer needs network access when the container starts.
  `wireguard-tools` stays on 1.0.20260223.

## [5.0.7] - 2026-12-21

### Changed

- Base image updated to `bfren/alpine-s6` [7.1.2](https://github.com/bfren/docker-alpine-s6/blob/v7.1.2/CHANGELOG.md),
  which moves to Nushell 0.118.0 - your own Nushell scripts may need changes. `wireguard-tools` stays on 1.0.20260223.

## [5.0.6] - 2026-12-16

### Security

- Base image updated to `bfren/alpine-s6` [7.1.1](https://github.com/bfren/docker-alpine-s6/blob/v7.1.1/CHANGELOG.md),
  which moves to Alpine 3.25.1 and fixes a use-after-free in BusyBox `awk` (CVE-2026-38753). `wireguard-tools` stays
  on 1.0.20260223.

## [5.0.5] - 2026-12-06

### Changed

- Base image updated to `bfren/alpine-s6` [7.1.0](https://github.com/bfren/docker-alpine-s6/blob/v7.1.0/CHANGELOG.md),
  which moves from Alpine 3.24 to 3.25, `bfren/alpine` 4.1.0 and BusyBox 1.38.0.
  `wireguard-tools` stays on 1.0.20260223 (build `1.0.20260223-r1`).

## [5.0.4] - 2026-12-03

### Changed

- Base image updated to `bfren/alpine-s6` [7.0.4](https://github.com/bfren/docker-alpine-s6/blob/v7.0.4/CHANGELOG.md),
  which adds `bf pkg install --fallback-revision` and `bf pkg installed`.

## [5.0.3] - 2026-11-25

### Added

- `docker-compose.yml` - the Quickstart example as a file you can copy.

### Changed

- Base image updated to `bfren/alpine-s6` 7.0.3, which rebuilds BusyBox, figlet and Nushell without changing
  their versions - see the [Alpine + S6 changelog](https://github.com/bfren/docker-alpine-s6/blob/main/CHANGELOG.md).

### Fixed

- README: the Quickstart is now numbered steps, the helper commands table shows how to run each command, and the choices
  when upgrading from `187.0.0` are clearer.

## [5.0.2] - 2026-11-10

### Changed

- Base image updated to `bfren/alpine-s6` 7.0.2, which updates Nushell to 0.117.0 (your own Nushell scripts may
  need changes), keeps the container starting when `BF_TZ` cannot be set, and no longer hides `CURRENT_FILE` and
  `FILE_PWD` from services - see the
  [Alpine + S6 changelog](https://github.com/bfren/docker-alpine-s6/blob/main/CHANGELOG.md).

### Fixed

- A peer can now be given `.254`, the last host address in the /24 - one more peer fits than before (253 with the
  default `BF_WIREGUARD_IP_START_PEERS_AT` of `2`).

## [5.0.1] - 2026-11-06

### Changed

- Base image updated to `bfren/alpine-s6` 7.0.1, which moves to Alpine 3.24.4 (with security fixes) and rebuilds
  BusyBox, figlet and Nushell - see the
  [Alpine + S6 changelog](https://github.com/bfren/docker-alpine-s6/blob/main/CHANGELOG.md).

## [5.0.0] - 2026-11-05

### Changed

- **Breaking:** base image updated to `bfren/alpine-s6` 7.0.0 - see the
  [Alpine + S6 changelog](https://github.com/bfren/docker-alpine-s6/blob/main/CHANGELOG.md).
  `bf env set` must now run as root.
- Images are built and published by the shared `bfren/docker` build workflow (`build.yml`), replacing the separate
  `dev.yml` and `publish.yml` workflows.

### Security

- Peer keys and configurations in `/config/peers.d` can only be read by root. They were readable by everyone, so any
  user on the host could read a peer's private key from the bind mount. Existing files are fixed on the next start.

[5.0.8]: https://github.com/bfren/docker-wireguard/compare/v5.0.7...v5.0.8
[5.0.7]: https://github.com/bfren/docker-wireguard/compare/v5.0.6...v5.0.7
[5.0.6]: https://github.com/bfren/docker-wireguard/compare/v5.0.5...v5.0.6
[5.0.5]: https://github.com/bfren/docker-wireguard/compare/v5.0.4...v5.0.5
[5.0.4]: https://github.com/bfren/docker-wireguard/compare/v5.0.3...v5.0.4
[5.0.3]: https://github.com/bfren/docker-wireguard/compare/v5.0.2...v5.0.3
[5.0.2]: https://github.com/bfren/docker-wireguard/compare/v5.0.1...v5.0.2
[5.0.1]: https://github.com/bfren/docker-wireguard/compare/v5.0.0...v5.0.1
[5.0.0]: https://github.com/bfren/docker-wireguard/compare/v4.0.4...v5.0.0
