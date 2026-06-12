# Research: sources/rust/tests/ui/repeat-expr/copy-check-when-count-inferred-later.rs

## Purpose
This negative UI test covers array repeat expression checking for `copy check when count inferred later`. It checks how `[value; count]` handles const counts, Copy requirements, fallback/inference timing, side effects, and diagnostics for malformed repeat counts.

## Important APIs/Data Structures
Important declarations/APIs visible in the file: fn `main`. Main semantic features: associated types/projections, array repeat expressions, name resolution and imports. The source is small and purpose-built: 9 physical lines, 8 nonblank lines, 0 attribute/directive-style Rust attribute lines, and 1 inline diagnostic marker lines. Representative code fragments: `fn main() {`; `let a = [String::new(); _];`; `let b: [_; 2] = a;`; `}`.

## Control Flow
The file uses `main` as the primary test entry point. Trait definitions or bounds participate in the checked flow. Key declarations are compiled together so their signatures and bodies create the expected constraints.

## Dependencies
Dependencies are intentionally minimal. The file uses only local declarations and the compiler/prelude context implied by the UI test harness.

## Integration Points
Integration point: this file lives under `sources/rust/tests/ui/repeat-expr` and is consumed by Rust compiletest as a UI fixture. The report path mirrors the source path so downstream research indexes can connect diagnostics and compiler behavior back to `sources/rust/tests/ui/repeat-expr/copy-check-when-count-inferred-later.rs`.

## Risks
Risk centers on delayed type inference for repeat counts and Copy/drop obligations; changes can accidentally force eager obligations, miss side effects, or alter diagnostics for non-usize counts. The file has 1 distinct expected diagnostic annotations, so stderr updates are likely when messages or spans change.

## Test/Build Signals
No special compile directives are visible; it relies on the default Rust UI test harness behavior for this file. Expected diagnostics include: `ERROR: the trait bound String: Copy is not satisfied`. The build signal is stable emission of the annotated compiler errors, notes, warnings, or help messages.
