# Research: sources/rust/src/bootstrap/src/core/build_steps/format.rs

## Purpose
This file implements repository formatting for `x fmt` and format checking. It chooses which Rust files to format, honors `rustfmt.toml` ignores, skips untracked files, optionally limits local runs to modified files, and runs multiple `rustfmt` child processes in batches.

## Important APIs/Data Structures
- `format(build, check, all, paths)` is the public entry point.
- `RustfmtStatus` models async child status: in progress, success, or failure.
- `rustfmt(...)` spawns one rustfmt command and returns a polling closure.
- `BuildStamp` stores the rustfmt version so modified-file caching is invalidated when rustfmt changes.
- `RustfmtConfig { ignore }` deserializes `rustfmt.toml`.
- `get_modified_rs_files` uses Git to find changed `.rs` files when safe.

## Control Flow
The entry point rejects non-stage-0 `x fmt`, rejects path arguments, and returns for dry runs. It enables full traversal in CI or with `--all`; otherwise, it attempts Git-aware modified-file formatting. It builds an `ignore` type matcher for Rust files, loads `rustfmt.toml`, converts ignore entries into override exclusions, skips untracked Git files, and adds modified-file whitelist overrides when possible. A parallel walker sends file paths over a bounded channel while a worker thread batches up to 64 files per rustfmt process, caps concurrent children at twice the bootstrap job count, polls running children, waits for the rest, prints formatted/checked paths, and updates the rustfmt version stamp only after success.

## Dependencies
The module depends on `ignore::WalkBuilder`, `ignore::types`, `ignore::overrides`, `build_helper::git::get_git_modified_files`, bootstrap `Builder`/`Kind`, `BuildStamp`, command helpers, and the configured `initial_rustfmt` binary.

## Integration Points
It is reached from the format command path, not through a `Step` implementation in this file. It integrates with bootstrap configuration for CI detection, dry-run behavior, job count, source root, initial rustfmt path, and Git config. It reads `rustfmt.toml` from the repository root and writes a rustfmt stamp in the build output.

## Risks
Modified-file formatting depends on Git availability and being inside a worktree; failures fall back to full formatting. `rustfmt.toml` entries beginning with `!` are rejected because whitelist overrides would change traversal semantics. Untracked files are intentionally skipped, so local new Rust files may not be formatted until added or `--all` is used. Child process batching and polling must propagate any rustfmt failure or `x fmt --check` can pass incorrectly.

## Test/Build Signals
Useful signals are `x fmt`, `x fmt --check`, `x fmt --all`, and CI format checks. Console messages identify skipped untracked files, modified-file mode, checked/formatted paths, and Git fallback warnings. A non-zero rustfmt child exits bootstrap with failure.
