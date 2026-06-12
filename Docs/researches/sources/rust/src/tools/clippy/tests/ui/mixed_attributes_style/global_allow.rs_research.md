# Research: sources/rust/src/tools/clippy/tests/ui/mixed_attributes_style/global_allow.rs
## Purpose
This Rust source is a Clippy UI test that exercises the Clippy `mixed_attributes_style` lint through focused positive and negative UI cases for mixed attributes style behavior. It is scoped to `sources/rust/src/tools/clippy/tests/ui/mixed_attributes_style/global_allow.rs` and uses compiletest annotations to assert diagnostic behavior. The file has 9 lines and 0 explicit diagnostic marker(s).
## Important APIs/Data Structures
- Targeted Clippy lint surface: `mixed_attributes_style`.
- Crate attributes/directives: `allow(clippy::mixed_attributes_style)`.
- Local definitions: fn `main`.
- Notable APIs and syntax under test: `module`.

## Control Flow
- Execution is organized around fn `main`.
- `main` acts as a compiletest container for expressions; most values are discarded because the diagnostic shape is the test oracle.
- There are no inline `//~` diagnostics; this is likely a check-pass, auxiliary, or stderr-driven fixture where successful compilation is the signal.

## Dependencies
- uses only local fixture code plus Rust core/std/prelude APIs visible in the file.
- Compiletest directives present in the file: `//@check-pass`.

## Integration Points
- Integrated as a Clippy UI fixture for `mixed_attributes_style`; compiletest compares emitted diagnostics at `//~` markers against the corresponding stderr/suggestion baselines.
- The report path mirrors the source path so research consumers can navigate from `sources/rust/src/tools/clippy/tests/ui/mixed_attributes_style/global_allow.rs` to this document directly.

## Risks
- The main risk is accidentally removing negative cases that protect against false positives while making the positive examples look cleaner.

## Test/Build Signals
- `//@check-pass` indicates the expected signal is successful compilation without unexpected diagnostics.
- The primary build signal is that the UI harness accepts this `mixed_attributes_style` fixture without unexpected diagnostics.
