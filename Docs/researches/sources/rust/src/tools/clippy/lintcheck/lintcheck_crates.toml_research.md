# Research: sources/rust/src/tools/clippy/lintcheck/lintcheck_crates.toml

## Purpose
This TOML file configures lintcheck inputs or CI behavior, listing crate sources or Clippy options consumed by the lintcheck runner. The file has 49 line(s), so changes should be reviewed in proportion to whether it is executable code, declarative configuration, or a compact fixture.

## Important APIs/Data Structures
Important data is declarative TOML: tables `[crates]`, `[recursive]`; keys `cargo`, `ripgrep`, `mdbook`, `rayon`, `serde`, `bitflags`, `log`, `quote`, `proc-macro2`, `rand`, `rand_core`, `regex`, `syn`, `anyhow`. These values are the API surface consumed by cargo, Clippy configuration loading, lintcheck, rustfmt, or rustup.

## Control Flow
There is no runtime control flow in this file. Control passes to the consuming tool, which parses these keys and changes build, lint, fixture, or configuration behavior accordingly.

## Dependencies
The configuration keys include `cargo`, `ripgrep`, `mdbook`, `rayon`, `serde`, `bitflags`, `log`, `quote`, `proc-macro2`, `rand`, `rand_core`, `regex`; these are consumed by Clippy config loading, lintcheck, rustfmt, rustup, or the relevant test harness.

## Integration Points
Integrated by the lintcheck binary, its CI configuration, and the crate-source manifests used to run Clippy across external crates.

## Risks
metadata values are often intentionally minimal or invalid; normalizing them can remove the test condition.

## Test/Build Signals
Signals come from building/running the lintcheck crate, invoking its subcommands, and comparing generated lintcheck logs in text, markdown, or JSON formats.
