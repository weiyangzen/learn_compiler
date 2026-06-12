# Research: sources/rust/tests/ui/box/leak-alloc.rs

## Purpose
`sources/rust/tests/ui/box/leak-alloc.rs` is a compile-fail UI test with inline expected diagnostics for `Box` allocation API feature gating and allocator behavior. It keeps the scenario compact so changes in compiler checking can be attributed to the specific constructs in this file rather than to broader project behavior.

## Important APIs/Data Structures
- Local functions and entry points: `allocate`, `deallocate`, `use_value`, `main`.
- Local data structures and aliases: `Alloc`.
- Inline diagnostic annotations (`//~`) are part of the test contract and bind errors, warnings, helps, or notes to nearby spans.

## Control Flow
`main` is the top-level driver; it constructs the local values, invokes helper functions, and either reaches the assertions for run-pass coverage or intentionally reaches annotated compile-time failures. The flow focuses on heap-owned values: constructing, moving, matching, unsizing, or dropping boxed values so compiler and library behavior is observed through a small executable or diagnostic scenario. Expected diagnostics include 1 distinct annotated message pattern(s), so diagnostic wording and span placement are part of the observable flow.

## Dependencies
imported crates/modules: `std::alloc::{AllocError, Allocator, Layout, System}`, `std::ptr::NonNull`, `std::boxed::Box`; feature gates: `allocator_api`.

## Integration Points
Rust compiletest consumes the `//@` directives and inline `//~` annotations to decide whether this file is a run-pass, check-pass, build-pass, or diagnostic UI test. The file connects parser/typeck handling of `box`/`Box` constructs with standard-library allocation APIs, drop glue, pattern lowering, and unstable `ThinBox` feature gates where present.

## Risks
- Inline diagnostics can become stale when compiler wording, primary spans, or suggestion labels change even if the semantic behavior is still correct.
- Box-related tests are sensitive to feature gates, allocation API stability, drop order, and pattern lowering changes.

## Test/Build Signals
- Compiletest infers the expected outcome from inline annotations and default UI-test behavior.
- Expected diagnostic patterns: `cannot move out of `alloc` because it is borrowed`.
- The file has no `//@` directives, so the surrounding UI test defaults carry the build behavior.
