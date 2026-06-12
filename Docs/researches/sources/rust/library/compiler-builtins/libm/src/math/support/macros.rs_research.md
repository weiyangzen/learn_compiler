# Research: sources/rust/library/compiler-builtins/libm/src/math/support/macros.rs

## Purpose
This module provides local macros needed by `libm` without adding dependencies. It includes conditional compilation branching, architecture implementation selection, compile-time hex float construction, and bit-equality assertions for tests.

## Important APIs/Data Structures
`cfg_if!` is a vendored dependency-free conditional item emitter. `select_implementation!` optionally returns from a public math function via `super::arch::<name>`. `hf16!`, `hf32!`, `hf64!`, and `hf128!` create const float literals. `assert_biteq!` compares exact float bit patterns with hex diagnostics.

## Control Flow
`cfg_if!` recursively emits the first matching branch while negating earlier predicates. `select_implementation!` first handles required arch paths, then feature-gated arch paths under `feature = "arch"`. The `hf*` macros bind a const value to force compile-time parsing.

## Dependencies
The hex macros call `$crate::support::hf*`. `assert_biteq!` depends on `Float`, `Int`, and `Hex`. The architecture selection macro assumes a sibling `arch` module and function names matching the public wrapper.

## Integration Points
These macros are used throughout math wrappers and support tests. `support/mod.rs` imports the file with `#[macro_use]`, making the macros available across the module tree.

## Risks
`select_implementation!` has fragile `super::arch` paths, noted in the source. Macro export is conditional on `unstable-public-internals`, so external visibility depends on feature configuration.

## Test/Build Signals
Behavior is indirectly tested through users: truncation arch selection builds, hex float parser tests use `hf*`, and float tests use `assert_biteq!`.
