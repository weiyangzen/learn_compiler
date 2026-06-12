# Research: sources/rust/library/portable-simd/crates/core_simd/tests/mask_ops_impl/mod.rs

## Purpose
Assembles the mask operator implementation test modules.

## Important APIs/Data Structures
Imports `mask_macros` with `#[macro_use]` and declares child modules `mask8`, `mask16`, `mask32`, `mask64`, and `masksize`. `mask8` is marked `#[rustfmt::skip]` to preserve local formatting.

## Control Flow
The module tree compiles the shared macro first, then compiles each concrete mask module so their `mask_tests!` invocations expand into runtime tests.

## Dependencies
Depends on the sibling files in `mask_ops_impl` and on the macro export being in scope for child modules.

## Integration Points
This is the internal module hub reached from `mask_ops.rs`; it controls which mask width families are included in the integration test target.

## Risks
Removing or renaming a child module silently changes coverage. Because tests are generated at compile time, errors may appear as macro expansion failures rather than direct source-level test failures.

## Test/Build Signals
A successful build confirms all concrete mask modules are present and can expand the shared macro. Runtime pass/fail details come from the generated child tests.
