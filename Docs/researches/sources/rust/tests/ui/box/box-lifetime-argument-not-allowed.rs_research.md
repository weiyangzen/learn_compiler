# Research: sources/rust/tests/ui/box/box-lifetime-argument-not-allowed.rs

## Purpose
`sources/rust/tests/ui/box/box-lifetime-argument-not-allowed.rs` is a compile-fail UI test with inline expected diagnostics for `Box`, unique pointer, and heap-owned value semantics. It keeps the scenario compact so changes in compiler checking can be attributed to the specific constructs in this file rather than to broader project behavior. The source comment states: "! Test that `Box` cannot be used with a lifetime argument."

## Important APIs/Data Structures
- Local functions and entry points: `main`.
- Local data structures and aliases: `Foo`, `takes`.
- Inline diagnostic annotations (`//~`) are part of the test contract and bind errors, warnings, helps, or notes to nearby spans.

## Control Flow
`main` is the top-level driver; it constructs the local values, invokes helper functions, and either reaches the assertions for run-pass coverage or intentionally reaches annotated compile-time failures. The flow focuses on heap-owned values: constructing, moving, matching, unsizing, or dropping boxed values so compiler and library behavior is observed through a small executable or diagnostic scenario. Expected diagnostics include 1 distinct annotated message pattern(s), so diagnostic wording and span placement are part of the observable flow.

## Dependencies
no external crate imports; the test is mostly self-contained Rust code.

## Integration Points
Rust compiletest consumes the `//@` directives and inline `//~` annotations to decide whether this file is a run-pass, check-pass, build-pass, or diagnostic UI test. The file connects parser/typeck handling of `box`/`Box` constructs with standard-library allocation APIs, drop glue, pattern lowering, and unstable `ThinBox` feature gates where present.

## Risks
- Inline diagnostics can become stale when compiler wording, primary spans, or suggestion labels change even if the semantic behavior is still correct.
- Box-related tests are sensitive to feature gates, allocation API stability, drop order, and pattern lowering changes.

## Test/Build Signals
- Compiletest infers the expected outcome from inline annotations and default UI-test behavior.
- Expected diagnostic patterns: `struct takes 0 lifetime arguments but 1 lifetime argument was supplied`.
- The file has no `//@` directives, so the surrounding UI test defaults carry the build behavior.
