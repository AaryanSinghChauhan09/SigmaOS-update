# SigmaOS-update

Channel-based update manager for SigmaOS. Tracks available updates
across release channels, applies them with snapshot + migration
semantics, and supports rollback.

- **Category:** Utilities
- **Engine:** update_manager
- **Language:** Rust

## Model

Updates carry an `id`, `kind` (`SystemPackage`, `SigmaOSComponent`,
`Firmware`, `Dotfiles`), source/target versions, a `Channel`
(`Stable`, `Beta`, `Edge`), a `requires_reboot` flag, and an optional
migration script id. `for_channel()` always includes `Stable` updates
plus whatever the active channel adds.

`apply` snapshots system state before installing and runs the update's
migration hook; `rollback <id>` restores the snapshot. `needs_reboot()`
reports whether any applied update requires a reboot.

## CLI

```
sigmaos-update status                  # status line (channel, pending, applied)
sigmaos-update channel <stable|beta|edge>
sigmaos-update check                   # count updates on current channel
sigmaos-update list                    # tabular list of channel updates
sigmaos-update apply <id>              # apply one update (prints snapshot #)
sigmaos-update apply-all               # apply every update on the channel
sigmaos-update rollback <id>           # roll back an applied update
sigmaos-update reboot-needed           # "reboot required" / "no reboot needed"
```

## Build & Test

```sh
cargo build
cargo test
cargo clippy -- -D warnings
cargo fmt --check
```

Part of the SigmaOS multi-repository component ecosystem.

## Debian-Track Readiness (Debian/Mint-style stability)

On the Debian track, `sigmaos-update` wraps `apt`/`unattended-upgrades`
with `apt-listchanges` review — it never invokes `pacman` on Debian
targets.

- [ ] Signed `.deb` publish into the `trixie-sigmaos` reprepro suite via
      `SigmaOS-pkgs-deb/scripts/publish-deb.sh` (maintainer GPG key,
      `SIGMAOS_DEB_SIGN_KEY` from CI secrets, never committed).
- [ ] Repo served over HTTPS at `SIGMAOS_DEB_REPO_URL`; referenced when
      building the Debian live image.
- [ ] Installed-system verification: `apt install sigmaos-update` on a
      clean trixie system; `piuparts` install/upgrade and `autopkgtest`
      smoke green in CI.
- [ ] Resolve unresolved `depends_on` (`SigmaOS-common`, `SigmaOS-packages`)
      and verify via `./tools-sigmaos.sh check`.

## What's next

- Declared next milestone: Hardware and runtime integration
- Harden edge cases, extend differential tests against the reference behavior, and wire the component into the ISO image / dependent suites.
- Agent entry points: `AGENTS.md` (rules), `STATUS.md` (current state + fleet connections), `COMPONENT.toml` (contract), `wiki/` (full docs).

## See Also

- [SigmaOS-update-system](https://github.com/AaryanSinghChauhan09/SigmaOS-update-system) — rolling-release update manager with channels and notifications
- [SigmaOS-pkg-solver](https://github.com/AaryanSinghChauhan09/SigmaOS-pkg-solver) — package solver
- [SigmaOS-downgrade](https://github.com/AaryanSinghChauhan09/SigmaOS-downgrade) — package downgrade

## Depends on

- [SigmaOS-system](https://github.com/AaryanSinghChauhan09/SigmaOS-system) — Base system orchestration, process supervision, and resource management
