# Research: sources/rust/src/tools/clippy/tests/ui/missing_inline_proc_macro.rs
## Purpose
This Rust source is a Clippy UI test that exercises the Clippy `missing_inline_in_public_items` lint through focused positive and negative UI cases for missing inline in public items behavior. It is scoped to `sources/rust/src/tools/clippy/tests/ui/missing_inline_proc_macro.rs` and uses compiletest annotations to assert diagnostic behavior. The file has 25 lines and 0 explicit diagnostic marker(s).
## Important APIs/Data Structures
- Targeted Clippy lint surface: `missing_inline_in_public_items`.
- Crate attributes/directives: `warn(clippy::missing_inline_in_public_items)`.
- Local definitions: fn `_foo`, fn `function_like`, fn `attribute`, fn `derive`.
- Notable APIs are mostly primitive expressions and attributes rather than named library calls.

## Control Flow
- Execution is organized around fn `_foo`, fn `function_like`, fn `attribute`, fn `derive`.
- There are no inline `//~` diagnostics; this is likely a check-pass, auxiliary, or stderr-driven fixture where successful compilation is the signal.

## Dependencies
- uses explicit imports/crates: proc_macro, proc_macro::TokenStream.
- Compiletest directives present in the file: `//@ check-pass`.

## Integration Points
- Integrated as a Clippy UI fixture for `missing_inline_in_public_items`; compiletest compares emitted diagnostics at `//~` markers against the corresponding stderr/suggestion baselines.
- The report path mirrors the source path so research consumers can navigate from `sources/rust/src/tools/clippy/tests/ui/missing_inline_proc_macro.rs` to this document directly.

## Risks
- Macro expansion cases are sensitive to whether Clippy reports at the call site or inside expanded code.

## Test/Build Signals
- `//@check-pass` indicates the expected signal is successful compilation without unexpected diagnostics.
- The primary build signal is that the UI harness accepts this `missing_inline_in_public_items` fixture without unexpected diagnostics.
