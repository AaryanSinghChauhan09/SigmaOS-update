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

## See Also

- [SigmaOS-update-system](https://github.com/AaryanSinghChauhan09/SigmaOS-update-system) — rolling-release update manager with channels and notifications
- [SigmaOS-pkg-solver](https://github.com/AaryanSinghChauhan09/SigmaOS-pkg-solver) — package solver
- [SigmaOS-downgrade](https://github.com/AaryanSinghChauhan09/SigmaOS-downgrade) — package downgrade
