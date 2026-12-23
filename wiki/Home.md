# SigmaOS-update

Update notifier & apply (apt backend)

## Overview

`SigmaOS-update` — Update notifier & apply (apt backend). It follows the fleet-wide
engineering principles: single responsibility, fail-fast errors, secure
defaults, AAA-tested code, and SigmaOS identity only.

## Component Contract

See `COMPONENT.toml` for the machine-readable contract (`provides`,
`depends_on`, maturity). See `AGENTS.md` for agent/contributor rules.

## Debian-Track Readiness (Debian/Mint-style stability)

On the Debian track, `sigmaos-update` wraps `apt`/`unattended-upgrades`
with `apt-listchanges` review — it never invokes `pacman` on Debian targets:

- [ ] Signed `.deb` publish into `trixie-sigmaos` via `SigmaOS-pkgs-deb/scripts/publish-deb.sh` (maintainer GPG key `SIGMAOS_DEB_SIGN_KEY` from CI secrets).
- [ ] Repo served over HTTPS at `SIGMAOS_DEB_REPO_URL`; referenced when building the Debian live image.
- [ ] Installed-system verification on clean trixie: `apt install sigmaos-update`; `piuparts` install/upgrade and `autopkgtest` smoke green in CI.

## Maintenance & R&D (Debian-like stability)

- Track Debian `apt`/`unattended-upgrades` stable releases and backport safe update-notify semantics compatible with SigmaOS identity.
- Maintain a compatibility matrix: every update subcommand vs. Debian `apt` reference behavior, with exit-code fidelity notes.
- Regression watch: run update tests on every Debian point release in CI; record results in `wiki/Regression-matrix.md`.
- Research: channel-based staged rollout with pre-update Btrfs snapshot + one-click rollback entry in bootloader.

## See Also

- [SigmaOS](https://github.com/AaryanSinghChauhan09/SigmaOS) — fleet connector and registry
