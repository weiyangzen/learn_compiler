# Research: sources/rust/src/tools/clippy/tests/ui/methods_fixable.rs
## Purpose
This Rust source is a Clippy UI test that exercises the Clippy `filter_next` lint through focused positive and negative UI cases for filter next behavior. It is scoped to `sources/rust/src/tools/clippy/tests/ui/methods_fixable.rs` and uses compiletest annotations to assert diagnostic behavior. The file has 26 lines and 3 explicit diagnostic marker(s).
## Important APIs/Data Structures
- Targeted Clippy lint surface: `filter_next`, `useless_vec`.
- Crate attributes/directives: `warn(clippy::filter_next); allow(clippy::useless_vec)`.
- Local definitions: fn `main`, fn `msrv_1_27`, fn `msrv_1_26`.
- Notable APIs and syntax under test: `next`.

## Control Flow
- Execution is organized around fn `main`, fn `msrv_1_27`, fn `msrv_1_26`.
- `main` acts as a compiletest container for expressions; most values are discarded because the diagnostic shape is the test oracle.
- Diagnostic expectations are embedded beside the triggering statements with `3` `//~` marker(s), so source order matters.

## Dependencies
- uses only local fixture code plus Rust core/std/prelude APIs visible in the file.

## Integration Points
- Integrated as a Clippy UI fixture for `filter_next`; compiletest compares emitted diagnostics at `//~` markers against the corresponding stderr/suggestion baselines.
- The filename indicates a rustfix/applicability path, so suggestion spans and machine-applicable rewrites are part of the contract.
- MSRV attributes in the fixture are integration points with Clippy version-gating logic.
- The report path mirrors the source path so research consumers can navigate from `sources/rust/src/tools/clippy/tests/ui/methods_fixable.rs` to this document directly.

## Risks
- Changing expression structure, binding names, or comments can move `//~` annotations and invalidate diagnostic span expectations.
- MSRV-gated examples must preserve the exact version thresholds or the expected lint/no-lint split changes.
- Auto-fix fixtures are especially sensitive to suggestion applicability, whitespace, and side-effect preservation.

## Test/Build Signals
- The primary build signal is the Clippy UI comparison for `filter_next` diagnostics at 3 annotated location(s).
