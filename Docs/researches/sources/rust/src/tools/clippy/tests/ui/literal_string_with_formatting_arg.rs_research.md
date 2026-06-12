# Research: sources/rust/src/tools/clippy/tests/ui/literal_string_with_formatting_arg.rs

## Purpose
This fixture checks `literal_string_with_formatting_args` for format-style placeholders embedded in literal strings passed as formatting arguments.

## Important APIs/Data Structures
Primary lint surface: `clippy::literal_string_with_formatting_args`, `clippy::unnecessary_literal_unwrap`. Functions include `compiler_macro`, `parse`, `regression_14007`, `main`. Types include structs none, enums none, and traits none. Macros defined here: none.

## Control Flow
`main` is the primary execution container for most lint trigger expressions; iteration constructs (`for` 3, `while` 0, `loop` 0); macro invocations and macro-generated spans (7 visible calls). The file arranges positive and negative examples so Clippy can compare lint-triggering expressions against allowed variants in the same crate.

## Dependencies
uses only the Rust standard/prelude surface visible from the source and the Clippy UI harness.

## Integration Points
The file is consumed by Clippy compiletest UI infrastructure through its path under `src/tools/clippy/tests/ui`. Inline `#![warn]`, `#![allow]`, feature gates, and `//@` directives define the expected diagnostic environment; matching `.stderr`/`.fixed` artifacts, when present in the wider suite, would be keyed by this source path.

## Risks
macro expansion boundaries are part of expected diagnostics.

## Test/Build Signals
66 source lines; lint attributes mention `clippy::literal_string_with_formatting_args`, `clippy::unnecessary_literal_unwrap`; no special compiletest directive beyond inline lint attributes.
