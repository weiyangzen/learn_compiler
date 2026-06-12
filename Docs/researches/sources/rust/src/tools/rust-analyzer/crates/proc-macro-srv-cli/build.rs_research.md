# Research: sources/rust/src/tools/rust-analyzer/crates/proc-macro-srv-cli/build.rs

## Purpose

Captures git commit metadata at build time so the CLI can report a rust-analyzer server version that includes commit hash and date when available.

## Important APIs and Data Structures

Important functions are `main`, `set_rerun`, and `set_commit_info`. The build script emits `cargo:rerun-if-env-changed=CFG_RELEASE`, watches `.git/HEAD`, and sets `RA_COMMIT_HASH`, `RA_COMMIT_SHORT_HASH`, and `RA_COMMIT_DATE` from `git log -1`.

## Control Flow

During build, Cargo runs the script, `set_rerun` walks upward from `CARGO_MANIFEST_DIR` to find `.git/HEAD`, and `set_commit_info` shells out to git. If git is unavailable or the command fails, commit env vars are simply not emitted.

## Dependencies

Depends on std `env`, `PathBuf`, and `process::Command`, plus the presence of a git checkout for richer metadata.

## Integration Points

The generated environment variables are consumed by `src/version.rs` and printed by `src/main.rs --version`, which the proc-macro client may use in too-new server diagnostics.

## Risks

The script assumes `git log` output has three whitespace-separated fields and uses `unwrap` after a successful command. Builds from source archives can lack `.git/HEAD`, producing only a warning and no commit info.

## Test and Build Signals

Build signals are Cargo build-script output and `rust-analyzer-proc-macro-srv --version`. Rebuild triggers should fire when `CFG_RELEASE` or `.git/HEAD` changes.
