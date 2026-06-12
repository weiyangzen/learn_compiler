# Research: sources/rust/src/tools/rust-analyzer/xtask/src/codegen/lints.rs

## Purpose
This generator builds rust-analyzer lint and unstable-feature descriptor tables from rustc, rustdoc, the unstable book, and Clippy metadata.

## Important APIs/Data Structures
`Severity` maps lint defaults to analyzer severities. Internal `Lint` stores description, default severity, and edition transition metadata. `ClippyLint` stores parsed Clippy id and help text. Output helpers emit `Lint` and `LintGroup` constants.

## Control Flow
`generate` clones or updates `target/rust`, initializes submodules, runs unstable-book generation, downloads a pinned Clippy lints JSON file, builds the combined generated Rust source, formats it, and checks/writes `crates/ide-db/src/generated/lints.rs`. Rust/rustdoc lints are parsed from `rustdoc +nightly -Whelp` across editions to infer warning/deny transitions.

## Dependencies
It depends on `xshell`, `edition::Edition`, `stdx::format_to`, shared codegen helpers, file listing utilities, `git`, `rustdoc +nightly`, `curl`, and rust's unstable-book tool.

## Integration Points
The generated descriptor file feeds IDE lint completions/severity metadata. This generator is intentionally excluded from default `codegen all` because it clones Rust.

## Risks
It is network- and toolchain-dependent. Parsers rely on current textual formats for `rustdoc -Whelp` and Clippy JSON. Pinned external revisions can go stale. The Clippy parser is ad hoc line parsing rather than full JSON parsing.

## Test/Build Signals
Run explicitly with `cargo xtask codegen lint-definitions --check` or without `--check` to update. Failures often indicate external format, network, or nightly-toolchain changes.
