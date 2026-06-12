# Research: sources/rust/tests/ui/repeat-expr/typo-in-repeat-expr-issue-80173.rs

## Purpose
This negative UI test covers array repeat expression checking for `typo in repeat expr issue 80173`. It checks how `[value; count]` handles const counts, Copy requirements, fallback/inference timing, side effects, and diagnostics for malformed repeat counts.

## Important APIs/Data Structures
Important declarations/APIs visible in the file: struct `Type`, struct `NewType`, fn `get_size`, const/static `fn`, fn `get_dyn_size`, fn `main`, const/static `size_b`, const/static `size_d`. Main semantic features: associated types/projections, array repeat expressions, name resolution and imports. The source is small and purpose-built: 70 physical lines, 53 nonblank lines, 1 attribute/directive-style Rust attribute lines, and 22 inline diagnostic marker lines. Representative code fragments: `#[derive(Copy, Clone)]`; `struct Type;`; `struct NewType;`; `const fn get_size() -> usize {`; `10`; `}`.

## Control Flow
The file uses `main` as the primary test entry point. Key declarations are compiled together so their signatures and bodies create the expected constraints.

## Dependencies
Dependencies are intentionally minimal. The file uses only local declarations and the compiler/prelude context implied by the UI test harness.

## Integration Points
Integration point: this file lives under `sources/rust/tests/ui/repeat-expr` and is consumed by Rust compiletest as a UI fixture. The report path mirrors the source path so downstream research indexes can connect diagnostics and compiler behavior back to `sources/rust/tests/ui/repeat-expr/typo-in-repeat-expr-issue-80173.rs`.

## Risks
Risk centers on delayed type inference for repeat counts and Copy/drop obligations; changes can accidentally force eager obligations, miss side effects, or alter diagnostics for non-usize counts. The file has 4 distinct expected diagnostic annotations, so stderr updates are likely when messages or spans change.

## Test/Build Signals
No special compile directives are visible; it relies on the default Rust UI test harness behavior for this file. Expected diagnostics include: `ERROR mismatched types`; `HELP replace the comma with a semicolon to create an array`; `HELP try using a conversion method`; `HELP replace the comma with a semicolon to create a vector`. The build signal is stable emission of the annotated compiler errors, notes, warnings, or help messages.
