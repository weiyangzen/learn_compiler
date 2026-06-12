# Research: sources/rust/library/portable-simd/Cargo.toml

## Purpose
This is the root workspace manifest for portable-simd. It declares workspace members, dependency sharing, and test optimization profile settings.

## Important APIs/Data Structures
The manifest uses workspace resolver `"1"`. Members are `crates/core_simd`, `crates/std_float`, and `crates/test_helpers`. Test profile overrides set `opt-level = 2` for all packages and specifically for `test_helpers`. The workspace dependency `proptest` is version `1.11` with default features disabled and `alloc` plus `f16` features enabled.

## Control Flow
Cargo uses this manifest to discover member crates and workspace dependencies. Test builds apply the profile overrides so property tests and helper code run with enough optimization for practical CI runtime.

## Dependencies
The only workspace dependency declared here is `proptest`. Member crates add their own dependencies and can inherit this dependency through `workspace = true`.

## Integration Points
CI workflows invoke cargo commands from this workspace root. `crates/core_simd/Cargo.toml` consumes the workspace `proptest` dependency for tests, and the root profile settings affect all member test builds.

## Risks
Resolver `"1"` preserves older feature resolution semantics; changing it could alter feature unification. Raising or lowering test optimization can affect CI runtime and behavior of tests sensitive to codegen.

## Test/Build Signals
`cargo fmt --all`, `cargo clippy --all-targets`, `cargo test`, `cargo doc`, and cross/wasm/Miri jobs all use this workspace manifest as their root configuration.
