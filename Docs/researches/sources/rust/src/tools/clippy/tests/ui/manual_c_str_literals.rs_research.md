# Research: sources/rust/src/tools/clippy/tests/ui/manual_c_str_literals.rs

## Purpose
This fixture tests Clippy recognition of `manual_c_str_literals` patterns: hand-written control flow, arithmetic, iterator, option/result, or collection code that should map to a clearer standard-library API, plus boundary cases where no suggestion should be emitted.

## Important APIs/Data Structures
Primary lint surface: `clippy::manual_c_str_literals`, `clippy::no_effect`. Functions include `pre_stabilization`, `post_stabilization`, `main`. Types include structs none, enums none, and traits none. Macros defined here: `cstr`, `macro_returns_c_str`, `macro_returns_byte_string`.

## Control Flow
`main` is the primary execution container for most lint trigger expressions; macro invocations and macro-generated spans (4 visible calls). The file arranges positive and negative examples so Clippy can compare lint-triggering expressions against allowed variants in the same crate.

## Dependencies
imports `std::ffi::CStr`. contains MSRV-gated expectations or version-named test functions.

## Integration Points
The file is consumed by Clippy compiletest UI infrastructure through its path under `src/tools/clippy/tests/ui`. Inline `#![warn]`, `#![allow]`, feature gates, and `//@` directives define the expected diagnostic environment; matching `.stderr`/`.fixed` artifacts, when present in the wider suite, would be keyed by this source path.

## Risks
the file is expected to compile cleanly, so unexpected diagnostics would regress expectation handling; MSRV-specific cases encode version-sensitive lint enablement; macro expansion boundaries are part of expected diagnostics.

## Test/Build Signals
77 source lines; lint attributes mention `clippy::manual_c_str_literals`, `clippy::no_effect`; revision/edition directives present; marked `//@ check-pass`.
