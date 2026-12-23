# SigmaOS-update Component Wiki

Update notifier & apply (apt backend)

## Component contract

- **Provides:** `update-agent`, `staged-rollout`, `rollback-daemon`
- **Depends on:** SigmaOS-common, SigmaOS-packages, SigmaOS-system
- **Maturity:** Implemented
- **Language:** rust

## Engineering principles

SigmaOS components follow fleet-wide rules: single responsibility,
fail-fast errors, secure defaults, SOLID/GRASP, DRY/KISS/YAGNI,
AAA + FIRST testing, SigmaOS identity only, GPL-3.0-or-later, and
`#![forbid(unsafe_code)]` outside kernel/driver modules.

## Development & verification

- Run the build/test/lint gates documented in `AGENTS.md` and `README.md`
  before committing (e.g. `cargo build`, `cargo test`,
  `cargo clippy -- -D warnings`, `cargo fmt --check` for Rust crates).
- Agents must read `.agents/skills/sigmaos-update-maintenance/SKILL.md` before changing code, tests, manifests, or docs.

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

- [Home](Home.md)
- [SigmaOS connector](https://github.com/AaryanSinghChauhan09/SigmaOS) — fleet registry and hub

---

*This page summarizes registry metadata; implementation status is established from the component repository's source, CI, and release evidence.*
