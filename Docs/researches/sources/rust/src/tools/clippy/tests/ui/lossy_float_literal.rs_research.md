# Research: sources/rust/src/tools/clippy/tests/ui/lossy_float_literal.rs

## Purpose
This fixture tests `lossy_float_literal` diagnostics for float literals whose written precision is not representable in the target float type.

## Important APIs/Data Structures
Primary lint surface: `clippy::lossy_float_literal`. Functions include `main`. Types include structs none, enums none, and traits none. Macros defined here: none.

## Control Flow
`main` is the primary execution container for most lint trigger expressions. The file arranges positive and negative examples so Clippy can compare lint-triggering expressions against allowed variants in the same crate.

## Dependencies
requires feature gates `f128`, `f16`.

## Integration Points
The file is consumed by Clippy compiletest UI infrastructure through its path under `src/tools/clippy/tests/ui`. Inline `#![warn]`, `#![allow]`, feature gates, and `//@` directives define the expected diagnostic environment; matching `.stderr`/`.fixed` artifacts, when present in the wider suite, would be keyed by this source path.

## Risks
nightly feature gates make behavior sensitive to compiler feature availability.

## Test/Build Signals
73 source lines; lint attributes mention `clippy::lossy_float_literal`; no special compiletest directive beyond inline lint attributes.
