# Research: sources/rustfmt/config_proc_macro/src/lib.rs

## Purpose
Defines the procedural macro crate entry points for config type generation and conditional test inclusion.

## Important APIs/data structures
Exports attribute macros `config_type`, `nightly_only_test`, `stable_only_test`, and `rustfmt_only_ci_test`. Internal modules are `attrs`, `config_type`, `item_enum`, `item_struct`, and `utils`.

## Control flow
`config_type` parses the input item and delegates generation. `nightly_only_test` emits input only for nightly/dev release channels. `stable_only_test` emits input only for stable. `rustfmt_only_ci_test` emits input in rustfmt CI, otherwise prepends `#[ignore]`.

## Dependencies
Depends on `proc_macro`, `syn`, `std::str::FromStr`, and local generation utilities. Conditional behavior is driven by compile-time environment variables `CFG_RELEASE_CHANNEL` and `RUSTFMT_CI`.

## Integration points
Used by rustfmt tests and config declarations. The conditional test macros are visible in cargo-fmt and main rustfmt tests to split nightly/stable expectations.

## Risks
Environment-variable decisions happen at macro crate compile time, not individual test runtime. Empty token streams remove tests entirely, which can hide accidental channel misconfiguration.

## Test/build signals
`tests/smoke.rs` verifies `config_type` compiles for a sample enum. Downstream tests exercise conditional test macros under different CI channels.
