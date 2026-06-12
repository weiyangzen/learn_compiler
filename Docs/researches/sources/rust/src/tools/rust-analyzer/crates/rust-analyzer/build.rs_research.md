# Research: sources/rust/src/tools/rust-analyzer/crates/rust-analyzer/build.rs

## Purpose
This build script injects version metadata into the rust-analyzer binary in `commit-hash date channel` form and sets a developer-only environment marker when not building a release.

## Important APIs/Data Structures
`main` calls `set_rerun` and `set_commit_info`, then conditionally emits `POKE_RA_DEVS=1`. `set_rerun` searches parent directories from `CARGO_MANIFEST_DIR` for `.git/HEAD` and emits Cargo rerun directives. `set_commit_info` shells out to `git log -1 --date=short --format=%H %h %cd` and emits `RA_COMMIT_HASH`, `RA_COMMIT_SHORT_HASH`, and `RA_COMMIT_DATE`.

## Control Flow
At build time, Cargo runs this script. It always watches `CFG_RELEASE`; it attempts to watch `.git/HEAD`; it attempts to collect Git metadata; and it silently skips metadata emission if Git is unavailable or the command fails.

## Dependencies
It uses only the standard library: `std::env`, `std::path::PathBuf`, and `std::process::Command`.

## Integration Points
The emitted environment variables are consumed by version reporting code in the rust-analyzer crate. `CFG_RELEASE` comes from the build/release environment and controls whether `POKE_RA_DEVS` is present.

## Risks
The script only emits a rerun directive for `.git/HEAD`, not necessarily the referenced branch file, so commit metadata may become stale in some incremental build scenarios. `String::from_utf8(...).unwrap()` and `parts.next().unwrap()` assume valid Git output if the command succeeds.

## Test/Build Signals
Cargo warnings are emitted if `.git/HEAD` cannot be found. Build output environment variables provide the practical signal that version metadata was discovered.
