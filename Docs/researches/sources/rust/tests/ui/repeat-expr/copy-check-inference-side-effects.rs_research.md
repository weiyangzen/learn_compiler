# Research: sources/rust/tests/ui/repeat-expr/copy-check-inference-side-effects.rs

## Purpose
This negative UI test covers array repeat expression checking for `copy check inference side effects`. It checks how `[value; count]` handles const counts, Copy requirements, fallback/inference timing, side effects, and diagnostics for malformed repeat counts.

## Important APIs/Data Structures
Important declarations/APIs visible in the file: struct `Foo`, const/static `N`, fn `clone`, fn `unify`, fn `works_if_inference_side_effects`, fn `works_if_fixed_point`, fn `main`. Main semantic features: associated types/projections, array repeat expressions, name resolution and imports. The source is small and purpose-built: 32 physical lines, 25 nonblank lines, 0 attribute/directive-style Rust attribute lines, and 2 inline diagnostic marker lines. Representative code fragments: `struct Foo<const N: usize>;`; `impl Clone for Foo<1> {`; `fn clone(&self) -> Self {`; `Self`; `}`; `}`.

## Control Flow
The file uses `main` as the primary test entry point. One or more `impl` blocks connect declarations to methods, trait implementations, or inherent associated items. Key declarations are compiled together so their signatures and bodies create the expected constraints.

## Dependencies
Dependencies are intentionally minimal. The file uses only local declarations and the compiler/prelude context implied by the UI test harness.

## Integration Points
Integration point: this file lives under `sources/rust/tests/ui/repeat-expr` and is consumed by Rust compiletest as a UI fixture. The report path mirrors the source path so downstream research indexes can connect diagnostics and compiler behavior back to `sources/rust/tests/ui/repeat-expr/copy-check-inference-side-effects.rs`.

## Risks
Risk centers on delayed type inference for repeat counts and Copy/drop obligations; changes can accidentally force eager obligations, miss side effects, or alter diagnostics for non-usize counts. The file has 2 distinct expected diagnostic annotations, so stderr updates are likely when messages or spans change.

## Test/Build Signals
No special compile directives are visible; it relies on the default Rust UI test harness behavior for this file. Expected diagnostics include: `ERROR: type annotations needed for [Foo<_>; 2]`; `ERROR: type annotations needed for [String; _]`. The build signal is stable emission of the annotated compiler errors, notes, warnings, or help messages.
