# Research: sources/rust/library/stdarch/crates/assert-instr-macro/Cargo.toml

## Purpose
This manifest defines the `assert-instr-macro` procedural macro crate used by stdarch tests to generate instruction-disassembly assertions.

## Important APIs/Data Structures
- Package: `assert-instr-macro` version `0.1.0`, edition 2024.
- Library: `proc-macro = true`, `test = false`.
- Dependencies: `proc-macro2`, `quote`, and `syn` with the `full` feature.
- Lint config: warns on unexpected cfgs and declares `cfg(optimized)` as expected.

## Control Flow
There is no runtime control flow in the manifest. Cargo uses it to build the proc macro and to validate accepted conditional compilation names.

## Dependencies
The macro implementation depends on token construction and parsing crates. The `optimized` cfg is produced by the crate's `build.rs`, so the lint configuration integrates with that build script.

## Integration Points
The crate is consumed by stdarch test support through `stdarch_test::assert_instr` paths and direct imports in architecture modules. It participates in the workspace through the root `Cargo.toml`.

## Risks
Disabling crate tests with `test = false` means confidence comes from downstream crates using the macro rather than local unit tests. If `build.rs` stops emitting `optimized`, unexpected-cfg lint behavior helps detect the mismatch. `syn` major-version behavior affects parsing accepted by the macro.

## Test/Build Signals
Workspace builds compile this proc macro when instruction assertion tests are enabled. Downstream `core_arch` tests provide functional signal by expanding and running generated assertions.
