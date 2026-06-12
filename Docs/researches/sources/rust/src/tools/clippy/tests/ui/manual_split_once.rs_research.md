# Research: sources/rust/src/tools/clippy/tests/ui/manual_split_once.rs
## Purpose
This Rust source is a Clippy UI test that exercises detection of string `splitn`/`rsplitn` patterns that can be expressed as `split_once` or `rsplit_once`. It is scoped to `sources/rust/src/tools/clippy/tests/ui/manual_split_once.rs` and uses compiletest annotations to assert diagnostic behavior. The file has 164 lines and 19 explicit diagnostic marker(s).
## Important APIs/Data Structures
- Targeted Clippy lint surface: `manual_split_once`, `iter_skip_next`, `iter_nth_zero`.
- Crate attributes/directives: `warn(clippy::manual_split_once); allow(unused, clippy::iter_skip_next, clippy::iter_nth_zero)`.
- Local definitions: fn `main`, fn `_f`, fn `indirect`, fn `_msrv_1_51`, fn `_msrv_1_52`.
- Notable APIs and syntax under test: `splitn`, `rsplitn`, `split_once`, `rsplit_once`, `next`, `next_tuple`, `map`, `Option`.

## Control Flow
- Execution is organized around fn `main`, fn `_f`, fn `indirect`, fn `_msrv_1_51`, fn `_msrv_1_52`.
- `main` acts as a compiletest container for expressions; most values are discarded because the diagnostic shape is the test oracle.
- Inline comments mark negative controls that must continue compiling without this lint firing.
- Diagnostic expectations are embedded beside the triggering statements with `19` `//~` marker(s), so source order matters.

## Dependencies
- uses explicit imports/crates: itertools, itertools::Itertools.

## Integration Points
- Integrated as a Clippy UI fixture for `manual_split_once`; compiletest compares emitted diagnostics at `//~` markers against the corresponding stderr/suggestion baselines.
- MSRV attributes in the fixture are integration points with Clippy version-gating logic.
- The report path mirrors the source path so research consumers can navigate from `sources/rust/src/tools/clippy/tests/ui/manual_split_once.rs` to this document directly.

## Risks
- Changing expression structure, binding names, or comments can move `//~` annotations and invalidate diagnostic span expectations.
- MSRV-gated examples must preserve the exact version thresholds or the expected lint/no-lint split changes.

## Test/Build Signals
- The primary build signal is the Clippy UI comparison for `manual_split_once` diagnostics at 19 annotated location(s).
