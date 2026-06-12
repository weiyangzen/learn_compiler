# Research: sources/rust/src/tools/clippy/tests/ui/manual_str_repeat.rs
## Purpose
This Rust source is a Clippy UI test that exercises the Clippy `manual_str_repeat` lint through focused positive and negative UI cases for manual str repeat behavior. It is scoped to `sources/rust/src/tools/clippy/tests/ui/manual_str_repeat.rs` and uses compiletest annotations to assert diagnostic behavior. The file has 75 lines and 10 explicit diagnostic marker(s).
## Important APIs/Data Structures
- Targeted Clippy lint surface: `manual_str_repeat`, `manual_repeat_n`.
- Crate attributes/directives: `allow(non_local_definitions, clippy::manual_repeat_n); warn(clippy::manual_str_repeat)`.
- Local definitions: struct `S`, fn `main`, fn `from_iter`, fn `_msrv_1_15`, fn `_msrv_1_16`, macro `m`, macro `repeat_m`.
- Notable APIs and syntax under test: `repeat`, `take`, `collect`, `Iterator`, `IntoIterator`, `FromIterator`.

## Control Flow
- Execution is organized around fn `main`, fn `from_iter`, fn `_msrv_1_15`, fn `_msrv_1_16`.
- Local types (struct `S`, macro `m`, macro `repeat_m`) provide receiver, trait, enum, or data-shape coverage for the lint.
- `main` acts as a compiletest container for expressions; most values are discarded because the diagnostic shape is the test oracle.
- Branching and loop constructs are used to separate lint-triggering forms from documented false-positive guards.
- Inline comments mark negative controls that must continue compiling without this lint firing.
- Diagnostic expectations are embedded beside the triggering statements with `10` `//~` marker(s), so source order matters.

## Dependencies
- uses explicit imports/crates: std::borrow::Cow, std::iter::repeat.

## Integration Points
- Integrated as a Clippy UI fixture for `manual_str_repeat`; compiletest compares emitted diagnostics at `//~` markers against the corresponding stderr/suggestion baselines.
- MSRV attributes in the fixture are integration points with Clippy version-gating logic.
- The report path mirrors the source path so research consumers can navigate from `sources/rust/src/tools/clippy/tests/ui/manual_str_repeat.rs` to this document directly.

## Risks
- Changing expression structure, binding names, or comments can move `//~` annotations and invalidate diagnostic span expectations.
- Macro expansion cases are sensitive to whether Clippy reports at the call site or inside expanded code.
- MSRV-gated examples must preserve the exact version thresholds or the expected lint/no-lint split changes.

## Test/Build Signals
- The primary build signal is the Clippy UI comparison for `manual_str_repeat` diagnostics at 10 annotated location(s).
