# Research: sources/rust/src/tools/clippy/tests/ui/manual_take.rs
## Purpose
This Rust source is a Clippy UI test that checks `mem::replace`-style option/default extraction patterns that should use `mem::take` when available. It is scoped to `sources/rust/src/tools/clippy/tests/ui/manual_take.rs` and uses compiletest annotations to assert diagnostic behavior. The file has 68 lines and 2 explicit diagnostic marker(s).
## Important APIs/Data Structures
- Targeted Clippy lint surface: `manual_take`.
- Crate attributes/directives: `warn(clippy::manual_take)`.
- Local definitions: fn `main`, fn `msrv_1_39`, fn `msrv_1_40`.
- Notable APIs and syntax under test: `take`.

## Control Flow
- Execution is organized around fn `main`, fn `msrv_1_39`, fn `msrv_1_40`.
- `main` acts as a compiletest container for expressions; most values are discarded because the diagnostic shape is the test oracle.
- Diagnostic expectations are embedded beside the triggering statements with `2` `//~` marker(s), so source order matters.

## Dependencies
- uses only local fixture code plus Rust core/std/prelude APIs visible in the file.

## Integration Points
- Integrated as a Clippy UI fixture for `manual_take`; compiletest compares emitted diagnostics at `//~` markers against the corresponding stderr/suggestion baselines.
- MSRV attributes in the fixture are integration points with Clippy version-gating logic.
- The report path mirrors the source path so research consumers can navigate from `sources/rust/src/tools/clippy/tests/ui/manual_take.rs` to this document directly.

## Risks
- Changing expression structure, binding names, or comments can move `//~` annotations and invalidate diagnostic span expectations.
- MSRV-gated examples must preserve the exact version thresholds or the expected lint/no-lint split changes.

## Test/Build Signals
- The primary build signal is the Clippy UI comparison for `manual_take` diagnostics at 2 annotated location(s).
