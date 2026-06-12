# Research: sources/rust/src/tools/rust-analyzer/crates/project-model/src/toolchain_info/version.rs

## Purpose
This file queries the Cargo or rustc toolchain version and parses it as `semver::Version` for version-gated project-model behavior.

## Important APIs and Data Structures
- `get(QueryConfig, extra_env) -> Result<Option<Version>, anyhow::Error>` is the crate-visible query.
- The expected output prefix is `cargo ` for Cargo mode and `rustc ` for Rustc mode.

## Control Flow
`get` selects a sysroot-aware Cargo or rustc command from `QueryConfig`, appends `--version`, executes through `utf8_stdout`, strips the expected prefix, parses the first following whitespace-separated token as semver, and returns `Ok(None)` with a warning if parsing fails.

## Dependencies
The file depends on `anyhow`, `rustc_hash::FxHashMap`, `semver::Version`, `toolchain::Tool`, `QueryConfig`, and `utf8_stdout`.

## Integration Points
Parsed versions gate features such as temporary lockfile support and Cargo compile-time dependency behavior in metadata/build-script command construction. The sysroot-aware command selection keeps version queries aligned with the project toolchain.

## Risks
Nonstandard toolchain wrappers or localized/version-modified output can fail prefix stripping or semver parsing. Command failure is returned as an error with context and can prevent version-gated behavior from being enabled.

## Test and Build Signals
Local tests assert that Cargo and Rustc query modes both complete successfully. Runtime signals include warnings when command output cannot be parsed as a semver version.
