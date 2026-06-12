# Research: sources/rust/src/tools/clippy/clippy_lints/src/incompatible_msrv.rs

## Purpose
This file implements `INCOMPATIBLE_MSRV`, warning when code uses standard-library items whose stability version is newer than the configured minimum supported Rust version.

## Important APIs/Data Structures
`IncompatibleMsrv` stores `Msrv`, an availability cache keyed by `(DefId, needs_const)`, a test-checking flag, known standard-library crates, and the most recently called path. `Availability` distinguishes feature-enabled items from stable-since versions. `StdCrates` records crate numbers for `alloc`, `core`, `core_arch`, `proc_macro`, `std`, and `std_detect`.

## Control Flow
`get_def_id_availability` recursively resolves stability or const-stability information, falling back to regular stability or parent items and then Rust 1.0. `emit_lint_if_under_msrv` ignores non-std crates and many compiler/std macro expansions, checks test suppression, compares stability against the current MSRV, and emits diagnostics with a cfg-attribute note when applicable. `check_expr` handles method calls, function calls, and path expressions while avoiding double-checking called paths. `check_ty` checks type paths, excluding moved C string diagnostic items.

## Dependencies
The implementation depends on rustc stability attributes, feature state, const-context detection, test detection, HIR path resolution, expansion metadata, and Clippy MSRV configuration.

## Integration Points
This standalone late lint is configured by `Conf::msrv` and `Conf::check_incompatible_msrv_in_tests`. It supports local `clippy::msrv` overrides through the `Msrv` helper and emits hints for cfg-gated code.

## Risks
Std crate enumeration is manually maintained. Macro/desugaring behavior is intentionally under-checked and noted by FIXME comments. Const stability fallback and parent recursion must remain aligned with rustc stability metadata.

## Test/Build Signals
Tests should cover functions, methods, type paths, const contexts, function pointers called later, tests with checking enabled/disabled, cfg_attr MSRV overrides, std macros/desugarings, feature-enabled unstable items, and CStr/CString exclusions.
