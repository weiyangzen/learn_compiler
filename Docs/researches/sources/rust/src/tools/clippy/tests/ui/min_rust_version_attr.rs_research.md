# Research: sources/rust/src/tools/clippy/tests/ui/min_rust_version_attr.rs
## Purpose
This Rust source is a Clippy UI test that exercises the Clippy `redundant_clone` lint through focused positive and negative UI cases for redundant clone behavior. It is scoped to `sources/rust/src/tools/clippy/tests/ui/min_rust_version_attr.rs` and uses compiletest annotations to assert diagnostic behavior. The file has 69 lines and 6 explicit diagnostic marker(s).
## Important APIs/Data Structures
- Targeted Clippy lint surface: `redundant_clone`, `msrv`.
- Crate attributes/directives: `allow(clippy::redundant_clone); feature(custom_inner_attributes); clippy::msrv = "1.42"; clippy::msrv = "1.43"`.
- Local definitions: fn `main`, fn `just_under_msrv`, fn `meets_msrv`, fn `just_above_msrv`, fn `no_patch_under`, fn `no_patch_meets`, fn `inner_attr_under`, fn `inner_attr_meets`, fn `scoping`, fn `should_warn`, fn `should_not_warn`.
- Notable APIs and syntax under test: `clone`.

## Control Flow
- Execution is organized around fn `main`, fn `just_under_msrv`, fn `meets_msrv`, fn `just_above_msrv`, fn `no_patch_under`, fn `no_patch_meets`, fn `inner_attr_under`, fn `inner_attr_meets`, fn `scoping`, fn `should_warn` and 1 more functions.
- `main` acts as a compiletest container for expressions; most values are discarded because the diagnostic shape is the test oracle.
- Diagnostic expectations are embedded beside the triggering statements with `6` `//~` marker(s), so source order matters.

## Dependencies
- requires feature gates: custom_inner_attributes.

## Integration Points
- Integrated as a Clippy UI fixture for `redundant_clone`; compiletest compares emitted diagnostics at `//~` markers against the corresponding stderr/suggestion baselines.
- MSRV attributes in the fixture are integration points with Clippy version-gating logic.
- The report path mirrors the source path so research consumers can navigate from `sources/rust/src/tools/clippy/tests/ui/min_rust_version_attr.rs` to this document directly.

## Risks
- Changing expression structure, binding names, or comments can move `//~` annotations and invalidate diagnostic span expectations.
- MSRV-gated examples must preserve the exact version thresholds or the expected lint/no-lint split changes.

## Test/Build Signals
- The primary build signal is the Clippy UI comparison for `redundant_clone` diagnostics at 6 annotated location(s).
