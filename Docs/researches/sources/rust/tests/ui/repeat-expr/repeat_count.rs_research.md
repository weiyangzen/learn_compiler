# Research: sources/rust/tests/ui/repeat-expr/repeat_count.rs

## Purpose
This negative UI test covers array repeat expression checking for `repeat count`. It checks how `[value; count]` handles const counts, Copy requirements, fallback/inference timing, side effects, and diagnostics for malformed repeat counts.

## Important APIs/Data Structures
Important declarations/APIs visible in the file: fn `main`, struct `I`. Main semantic features: associated types/projections, array repeat expressions, name resolution and imports. The source is small and purpose-built: 38 physical lines, 36 nonblank lines, 0 attribute/directive-style Rust attribute lines, and 19 inline diagnostic marker lines. Representative code fragments: `fn main() {`; `let n = 1;`; `let a = [0; n];`; `let b = [0; ()];`; `let c = [0; true];`; `let d = [0; 0.5];`.

## Control Flow
The file uses `main` as the primary test entry point. Key declarations are compiled together so their signatures and bodies create the expected constraints.

## Dependencies
Dependencies are intentionally minimal. The file uses only local declarations and the compiler/prelude context implied by the UI test harness.

## Integration Points
Integration point: this file lives under `sources/rust/tests/ui/repeat-expr` and is consumed by Rust compiletest as a UI fixture. The report path mirrors the source path so downstream research indexes can connect diagnostics and compiler behavior back to `sources/rust/tests/ui/repeat-expr/repeat_count.rs`.

## Risks
Risk centers on delayed type inference for repeat counts and Copy/drop obligations; changes can accidentally force eager obligations, miss side effects, or alter diagnostics for non-usize counts. The file has 11 distinct expected diagnostic annotations, so stderr updates are likely when messages or spans change.

## Test/Build Signals
Harness directives/attributes: @ dont-require-annotations: NOTE. Expected diagnostics include: `ERROR attempt to use a non-constant value in a constant [E0435]`; `ERROR mismatched types`; `NOTE expected usize, found ()`; `NOTE expected usize, found bool`; `NOTE expected usize, found floating-point number`; `NOTE expected usize, found &str`. The build signal is stable emission of the annotated compiler errors, notes, warnings, or help messages.
