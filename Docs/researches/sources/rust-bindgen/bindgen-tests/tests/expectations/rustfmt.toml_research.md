# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/rustfmt.toml

## Purpose
Disables rustfmt for the expectation crate so generated binding snapshots remain byte-for-byte stable.

## Important APIs/Data Structures
Sets `disable_all_formatting = true`.

## Control Flow
When `cargo fmt` or `rustfmt` reaches this crate, formatting is bypassed for the generated expectation files.

## Dependencies
Depends on rustfmt recognizing this configuration file in the expectation crate directory.

## Integration Points
Protects generated snapshots from style churn during workspace formatting jobs.

## Risks
Generated files remain intentionally unformatted and may diverge from normal style; if rustfmt behavior changes, the config must still be honored to avoid mass snapshot churn.

## Test/Build Signals
`cargo +nightly fmt -- --check` should not rewrite expectation files in this crate.
