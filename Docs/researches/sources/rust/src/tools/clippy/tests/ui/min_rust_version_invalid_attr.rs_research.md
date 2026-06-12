# Research: sources/rust/src/tools/clippy/tests/ui/min_rust_version_invalid_attr.rs
## Purpose
This Rust source is a Clippy UI test that exercises the Clippy `msrv` lint through focused positive and negative UI cases for msrv behavior. It is scoped to `sources/rust/src/tools/clippy/tests/ui/min_rust_version_invalid_attr.rs` and uses compiletest annotations to assert diagnostic behavior. The file has 25 lines and 4 explicit diagnostic marker(s).
## Important APIs/Data Structures
- Targeted Clippy lint surface: `msrv`.
- Crate attributes/directives: `feature(custom_inner_attributes); clippy::msrv = "invalid.version"; clippy::msrv = "1.40"; clippy::msrv = "=1.35.0"`.
- Local definitions: fn `main`, fn `outer_attr`.
- Notable APIs are mostly primitive expressions and attributes rather than named library calls.

## Control Flow
- Execution is organized around fn `main`, fn `outer_attr`.
- `main` acts as a compiletest container for expressions; most values are discarded because the diagnostic shape is the test oracle.
- Diagnostic expectations are embedded beside the triggering statements with `4` `//~` marker(s), so source order matters.

## Dependencies
- requires feature gates: custom_inner_attributes.
- Compiletest directives present in the file: `//@compile-flags: -Zdeduplicate-diagnostics=yes`.

## Integration Points
- Integrated as a Clippy UI fixture for `msrv`; compiletest compares emitted diagnostics at `//~` markers against the corresponding stderr/suggestion baselines.
- MSRV attributes in the fixture are integration points with Clippy version-gating logic.
- The report path mirrors the source path so research consumers can navigate from `sources/rust/src/tools/clippy/tests/ui/min_rust_version_invalid_attr.rs` to this document directly.

## Risks
- Changing expression structure, binding names, or comments can move `//~` annotations and invalidate diagnostic span expectations.
- MSRV-gated examples must preserve the exact version thresholds or the expected lint/no-lint split changes.

## Test/Build Signals
- `compile-flags` directives alter the rustc/compiletest invocation and must be preserved when reproducing results.
- The primary build signal is the Clippy UI comparison for `msrv` diagnostics at 4 annotated location(s).
