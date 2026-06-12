# Research: sources/rust/src/tools/clippy/tests/ui/missing_const_for_thread_local.rs
## Purpose
This Rust source is a Clippy UI test that exercises the Clippy `missing_const_for_thread_local` lint through focused positive and negative UI cases for missing const for thread local behavior. It is scoped to `sources/rust/src/tools/clippy/tests/ui/missing_const_for_thread_local.rs` and uses compiletest annotations to assert diagnostic behavior. The file has 78 lines and 6 explicit diagnostic marker(s).
## Important APIs/Data Structures
- Targeted Clippy lint surface: `missing_const_for_thread_local`.
- Crate attributes/directives: `warn(clippy::missing_const_for_thread_local)`.
- Local definitions: fn `main`, fn `issue_12637`, fn `f`.
- Notable APIs and syntax under test: `String::new`, `thread_local`, `panic!`, `unreachable!`, `todo!`.

## Control Flow
- Execution is organized around fn `main`, fn `issue_12637`, fn `f`.
- `main` acts as a compiletest container for expressions; most values are discarded because the diagnostic shape is the test oracle.
- Branching and loop constructs are used to separate lint-triggering forms from documented false-positive guards.
- Diagnostic expectations are embedded beside the triggering statements with `6` `//~` marker(s), so source order matters.

## Dependencies
- uses explicit imports/crates: std::cell::{Cell, RefCell}.

## Integration Points
- Integrated as a Clippy UI fixture for `missing_const_for_thread_local`; compiletest compares emitted diagnostics at `//~` markers against the corresponding stderr/suggestion baselines.
- MSRV attributes in the fixture are integration points with Clippy version-gating logic.
- The report path mirrors the source path so research consumers can navigate from `sources/rust/src/tools/clippy/tests/ui/missing_const_for_thread_local.rs` to this document directly.

## Risks
- Changing expression structure, binding names, or comments can move `//~` annotations and invalidate diagnostic span expectations.
- MSRV-gated examples must preserve the exact version thresholds or the expected lint/no-lint split changes.

## Test/Build Signals
- The primary build signal is the Clippy UI comparison for `missing_const_for_thread_local` diagnostics at 6 annotated location(s).
