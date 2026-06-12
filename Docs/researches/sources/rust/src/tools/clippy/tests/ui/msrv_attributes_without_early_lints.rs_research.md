# Research: sources/rust/src/tools/clippy/tests/ui/msrv_attributes_without_early_lints.rs
## Purpose
This Rust source is a Clippy UI test that exercises the Clippy `all` lint through focused positive and negative UI cases for all behavior. It is scoped to `sources/rust/src/tools/clippy/tests/ui/msrv_attributes_without_early_lints.rs` and uses compiletest annotations to assert diagnostic behavior. The file has 15 lines and 0 explicit diagnostic marker(s).
## Important APIs/Data Structures
- Targeted Clippy lint surface: `all`, `pedantic`, `restriction`, `nursery`, `ptr_as_ptr`.
- Crate attributes/directives: `allow(clippy::all, clippy::pedantic, clippy::restriction, clippy::nursery); forbid(clippy::ptr_as_ptr)`.
- Local definitions: fn `f`.
- Notable APIs are mostly primitive expressions and attributes rather than named library calls.

## Control Flow
- Execution is organized around fn `f`.
- There are no inline `//~` diagnostics; this is likely a check-pass, auxiliary, or stderr-driven fixture where successful compilation is the signal.

## Dependencies
- uses only local fixture code plus Rust core/std/prelude APIs visible in the file.
- Compiletest directives present in the file: `//@check-pass`.

## Integration Points
- Integrated as a Clippy UI fixture for `all`; compiletest compares emitted diagnostics at `//~` markers against the corresponding stderr/suggestion baselines.
- MSRV attributes in the fixture are integration points with Clippy version-gating logic.
- The report path mirrors the source path so research consumers can navigate from `sources/rust/src/tools/clippy/tests/ui/msrv_attributes_without_early_lints.rs` to this document directly.

## Risks
- MSRV-gated examples must preserve the exact version thresholds or the expected lint/no-lint split changes.

## Test/Build Signals
- `//@check-pass` indicates the expected signal is successful compilation without unexpected diagnostics.
- The primary build signal is that the UI harness accepts this `all` fixture without unexpected diagnostics.
