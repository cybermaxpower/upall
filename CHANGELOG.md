## [1.6.10] - 2026-12-18

### Added
- Added `--frontend MODE` CLI option and `UPALL_DEBIAN_FRONTEND` support (defaulting to `noninteractive`) to scope `DEBIAN_FRONTEND` to APT upgrade and cleanup commands without altering system-wide `debconf` settings[cite: 2].
- Documented `--frontend MODE` in `--help` output[cite: 2].
- Added `KEEPALIVE_PID` tracking and an `EXIT` trap to clean up the background `sudo` keepalive loop on exit.
- Normalized and validated `DEBIAN_FRONTEND_MODE` against known `debconf` frontends before running APT.

### Changed
- Tidied argument-parsing indentation, option ordering, and spacing in `upall`[cite: 2].
