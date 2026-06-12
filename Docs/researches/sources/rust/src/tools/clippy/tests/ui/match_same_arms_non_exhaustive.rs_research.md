# Research: sources/rust/src/tools/clippy/tests/ui/match_same_arms_non_exhaustive.rs
## Purpose
This Rust source is a Clippy UI test that checks match expressions with duplicate arm bodies while preserving guards, bindings, and exhaustiveness. It is scoped to `sources/rust/src/tools/clippy/tests/ui/match_same_arms_non_exhaustive.rs` and uses compiletest annotations to assert diagnostic behavior. The file has 75 lines and 5 explicit diagnostic marker(s).
## Important APIs/Data Structures
- Targeted Clippy lint surface: `match_same_arms`.
- Crate attributes/directives: `feature(non_exhaustive_omitted_patterns_lint); warn(clippy::match_same_arms); no_main; deny(non_exhaustive_omitted_patterns)`.
- Local definitions: fn `repeat`, fn `f`, fn `g`.
- Notable APIs and syntax under test: `repeat`, `match`, `panic!`.

## Control Flow
- Execution is organized around fn `repeat`, fn `f`, fn `g`.
- Branching and loop constructs are used to separate lint-triggering forms from documented false-positive guards.
- Diagnostic expectations are embedded beside the triggering statements with `5` `//~` marker(s), so source order matters.

## Dependencies
- uses explicit imports/crates: std::sync::atomic::Ordering, super::*, super::*.
- requires feature gates: non_exhaustive_omitted_patterns_lint.

## Integration Points
- Integrated as a Clippy UI fixture for `match_same_arms`; compiletest compares emitted diagnostics at `//~` markers against the corresponding stderr/suggestion baselines.
- The report path mirrors the source path so research consumers can navigate from `sources/rust/src/tools/clippy/tests/ui/match_same_arms_non_exhaustive.rs` to this document directly.

## Risks
- Changing expression structure, binding names, or comments can move `//~` annotations and invalidate diagnostic span expectations.

## Test/Build Signals
- The primary build signal is the Clippy UI comparison for `match_same_arms` diagnostics at 5 annotated location(s).
