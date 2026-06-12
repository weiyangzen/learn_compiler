# Research: sources/rust/src/tools/clippy/tests/ui/manual_slice_size_calculation.rs
## Purpose
This Rust source is a Clippy UI test that exercises the Clippy `manual_slice_size_calculation` lint through focused positive and negative UI cases for manual slice size calculation behavior. It is scoped to `sources/rust/src/tools/clippy/tests/ui/manual_slice_size_calculation.rs` and uses compiletest annotations to assert diagnostic behavior. The file has 86 lines and 11 explicit diagnostic marker(s).
## Important APIs/Data Structures
- Targeted Clippy lint surface: `manual_slice_size_calculation`.
- Crate attributes/directives: `allow(unused); warn(clippy::manual_slice_size_calculation)`.
- Local definitions: struct `IcedSlice`, fn `main`, fn `const_ok`, fn `const_before_msrv`, fn `issue_14802`, fn `get_len`.
- Notable APIs are mostly primitive expressions and attributes rather than named library calls.

## Control Flow
- Execution is organized around fn `main`, fn `const_ok`, fn `const_before_msrv`, fn `issue_14802`, fn `get_len`.
- Local types (struct `IcedSlice`) provide receiver, trait, enum, or data-shape coverage for the lint.
- `main` acts as a compiletest container for expressions; most values are discarded because the diagnostic shape is the test oracle.
- Diagnostic expectations are embedded beside the triggering statements with `11` `//~` marker(s), so source order matters.

## Dependencies
- uses explicit imports/crates: proc_macros, core::mem::{align_of, size_of}, proc_macros::external.
- depends on compiletest auxiliary crates: //@aux-build:proc_macros.rs.
- Compiletest directives present in the file: `//@aux-build:proc_macros.rs`.

## Integration Points
- Integrated as a Clippy UI fixture for `manual_slice_size_calculation`; compiletest compares emitted diagnostics at `//~` markers against the corresponding stderr/suggestion baselines.
- MSRV attributes in the fixture are integration points with Clippy version-gating logic.
- The report path mirrors the source path so research consumers can navigate from `sources/rust/src/tools/clippy/tests/ui/manual_slice_size_calculation.rs` to this document directly.

## Risks
- Changing expression structure, binding names, or comments can move `//~` annotations and invalidate diagnostic span expectations.
- Macro expansion cases are sensitive to whether Clippy reports at the call site or inside expanded code.
- MSRV-gated examples must preserve the exact version thresholds or the expected lint/no-lint split changes.

## Test/Build Signals
- `aux-build` directives require the named support crate(s) to be built before this fixture.
- The primary build signal is the Clippy UI comparison for `manual_slice_size_calculation` diagnostics at 11 annotated location(s).
