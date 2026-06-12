# Research: sources/rust/src/tools/rustfmt/build.rs

## Purpose
This build script writes compile-time commit metadata into `OUT_DIR/commit-info.txt` for the `rustfmt --version` output. It also tells Cargo when relevant git or channel inputs should trigger a rebuild.

## Important APIs/Data Structures
The main data artifact is `commit-info.txt`. Helper functions include `commit_info`, `channel`, `commit_hash`, and `commit_date`. `commit_hash` truncates `git rev-parse HEAD` output to ten bytes, while `commit_date` uses `git log -1 --date=short`.

## Control Flow
`main` conditionally emits `cargo:rerun-if-changed=.git/HEAD`, always emits `cargo:rerun-if-env-changed=CFG_RELEASE_CHANNEL`, resolves `OUT_DIR`, and writes the best-effort metadata string. If hash or date lookup fails, `commit_info` returns an empty string.

## Dependencies
It depends on `std::env`, file I/O, `PathBuf`, and spawning `git`. No external crate dependency is used.

## Integration Points
`src/bin/main.rs` includes the generated file when printing version information. The script is wired through the `build = "build.rs"` field in `Cargo.toml`.

## Risks
The git commands are best effort, so packaged builds or dependent builds outside a git checkout may omit commit details. The hash truncation operates on raw stdout bytes and assumes UTF-8 after truncation.

## Test/Build Signals
`cargo build` should create the output file. Running `rustfmt --version` after a git checkout build should show package version plus channel/hash/date metadata.
