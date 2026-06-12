# Research: sources/rust/tests/ui/eii/duplicate/duplicate3.rs

## Purpose
This UI test checks duplicate-name handling, duplicate symbols, repeated parameters, derive interactions, or overlapping inherent impl detection. The file-specific focus is `duplicate3.rs` (duplicate3). It carries expected diagnostics such as `ERROR multiple implementations of `#[eii1]``.

## Important APIs/Data Structures
- Functions/methods: `main`.
- Feature gates: `extern_item_impls`.
- Expected diagnostics: `ERROR multiple implementations of `#[eii1]``.

## Control Flow
- Execution or compile-time checking reaches `fn main`, which sets up the minimal values, calls, or assertions needed for the regression.
- Negative-path behavior is explicit: 1 diagnostic marker(s) identify where compilation must fail or warn.

## Dependencies
- declares extern crates `impl1`, `impl2`, `impl3`, `impl4`.
- compiletest auxiliary directives: `aux-build: impl1.rs`, `aux-build: impl2.rs`, `aux-build: impl3.rs`, `aux-build: impl4.rs`.
- requires feature gates `extern_item_impls`.

## Integration Points
- Integrates name resolution, symbol generation, namespace collision checks, derive expansion, and inherent-impl overlap detection.
- Auxiliary-crate usage means metadata export/import must remain consistent across compiletest stages.

## Risks
- diagnostic wording, labels, or primary spans can drift and require stderr/annotation updates.
- unstable feature gates may be renamed, stabilized, or have changed semantics.
- namespace or symbol collision tests can be affected by resolver, macro expansion, or mangling changes.

## Test/Build Signals
- Compiletest directives visible in the source: `aux-build: impl1.rs`, `aux-build: impl2.rs`, `aux-build: impl3.rs`, `aux-build: impl4.rs`, `ignore-backends: gcc`, `ignore-windows`.
- Expected diagnostics are part of the pass condition: 1 marker(s) are present.
- Ignore directives constrain the valid targets or backends for this test.
- The source has 19 line(s), so review should focus on the local regression rather than broad project behavior.
