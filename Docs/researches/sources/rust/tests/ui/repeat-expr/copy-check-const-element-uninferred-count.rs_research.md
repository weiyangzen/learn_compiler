# Research: sources/rust/tests/ui/repeat-expr/copy-check-const-element-uninferred-count.rs

## Purpose
This negative UI test covers array repeat expression checking for `copy check const element uninferred count`. It checks how `[value; count]` handles const counts, Copy requirements, fallback/inference timing, side effects, and diagnostics for malformed repeat counts.

## Important APIs/Data Structures
Important declarations/APIs visible in the file: trait `Trait`, const/static `N`, fn `tie_and_make_goal`, fn `const_block`, fn `const_item`, const/static `MY_CONST`, fn `assoc_const`, trait `Dummy`, const/static `ASSOC`, fn `const_block_but_uninferred`, fn `main`. Main semantic features: associated types/projections, array repeat expressions, name resolution and imports. The source is small and purpose-built: 70 physical lines, 53 nonblank lines, 0 attribute/directive-style Rust attribute lines, and 1 inline diagnostic marker lines. Representative code fragments: `trait Trait<const N: usize> {}`; `impl Trait<2> for i32 {}`; `impl Trait<2> for u32 {}`; `fn tie_and_make_goal<const N: usize, T: Trait<N>>(_: &T, _: &[String; N]) {}`; `fn const_block() {`; `let a = [const { String::new() }; _];`.

## Control Flow
The file uses `main` as the primary test entry point. One or more `impl` blocks connect declarations to methods, trait implementations, or inherent associated items. Trait definitions or bounds participate in the checked flow. Key declarations are compiled together so their signatures and bodies create the expected constraints.

## Dependencies
Dependencies are intentionally minimal. The file uses only local declarations and the compiler/prelude context implied by the UI test harness.

## Integration Points
Integration point: this file lives under `sources/rust/tests/ui/repeat-expr` and is consumed by Rust compiletest as a UI fixture. The report path mirrors the source path so downstream research indexes can connect diagnostics and compiler behavior back to `sources/rust/tests/ui/repeat-expr/copy-check-const-element-uninferred-count.rs`.

## Risks
Risk centers on delayed type inference for repeat counts and Copy/drop obligations; changes can accidentally force eager obligations, miss side effects, or alter diagnostics for non-usize counts. The file has 1 distinct expected diagnostic annotations, so stderr updates are likely when messages or spans change.

## Test/Build Signals
No special compile directives are visible; it relies on the default Rust UI test harness behavior for this file. Expected diagnostics include: `ERROR: type annotations needed for [String; _]`. The build signal is stable emission of the annotated compiler errors, notes, warnings, or help messages.
