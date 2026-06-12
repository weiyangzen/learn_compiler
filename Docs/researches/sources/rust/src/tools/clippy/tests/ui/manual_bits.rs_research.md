# Research: sources/rust/src/tools/clippy/tests/ui/manual_bits.rs

## Purpose
This fixture tests Clippy recognition of `manual_bits` patterns: hand-written control flow, arithmetic, iterator, option/result, or collection code that should map to a clearer standard-library API, plus boundary cases where no suggestion should be emitted.

## Important APIs/Data Structures
Primary lint surface: `clippy::manual_bits`, `clippy::no_effect`, `clippy::unnecessary_cast`, `clippy::unnecessary_operation`, `clippy::useless_conversion`. Functions include `main`, `should_not_lint`. Types include structs none, enums none, and traits none. Macros defined here: `bits_via_macro`.

## Control Flow
`main` is the primary execution container for most lint trigger expressions; macro invocations and macro-generated spans (2 visible calls). The file arranges positive and negative examples so Clippy can compare lint-triggering expressions against allowed variants in the same crate.

## Dependencies
imports `std::mem::{size_of, size_of_val}`.

## Integration Points
The file is consumed by Clippy compiletest UI infrastructure through its path under `src/tools/clippy/tests/ui`. Inline `#![warn]`, `#![allow]`, feature gates, and `//@` directives define the expected diagnostic environment; matching `.stderr`/`.fixed` artifacts, when present in the wider suite, would be keyed by this source path.

## Risks
macro expansion boundaries are part of expected diagnostics.

## Test/Build Signals
98 source lines; lint attributes mention `clippy::manual_bits`, `clippy::no_effect`, `clippy::unnecessary_cast`, `clippy::unnecessary_operation`, `clippy::useless_conversion`; no special compiletest directive beyond inline lint attributes.
