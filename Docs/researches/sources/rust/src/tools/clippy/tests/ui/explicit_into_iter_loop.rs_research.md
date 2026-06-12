# Research: sources/rust/src/tools/clippy/tests/ui/explicit_into_iter_loop.rs

## Purpose
This Clippy UI test fixture targets explicit `into_iter` in `for` loop heads, should implement trait. It encodes positive and negative examples as compiletest diagnostics so lint changes can be compared against expected output.

## Important APIs/Data Structures
functions: `main`, `_takes_iterator`, `into_iter`, `next`, `issue14630`. structs: `T`, `U`, `S`, `I`. impls: `IntoIterator for &T`, `IntoIterator for &mut U`, `S`. macros: `mac`.

## Control Flow
`main` is the primary execution/compilation surface; it constructs small expressions that the lint pass visits during type checking and lint emission. Helper/test functions such as `_takes_iterator`, `into_iter`, `next`, `issue14630` isolate individual trigger shapes. Macro expansion is part of the flow; the fixture distinguishes spans originating in the test file from spans supplied by helper macros. Loop constructs are present to expose iterator, counter, or empty-loop behavior to the lint pass.

## Dependencies
`standard library APIs`. Lints explicitly involved include `explicit_into_iter_loop`, `should_implement_trait`.

## Integration Points
Lint configuration is declared through `warn(clippy::explicit_into_iter_loop)`, `allow(clippy::should_implement_trait)`. Expected diagnostics are embedded with compiletest `//~` annotations (7 marker lines). It integrates with Clippy through the UI test harness, where the Rust source plus expected stderr/output files define the contract for lint behavior.

## Risks
Macro hygiene and expansion spans can move diagnostics or suppress suggestions if the lint starts treating generated code differently.

## Test/Build Signals
The strongest build signal is the presence of 7 expected diagnostic marker lines.

## Source Notes
The fixture has 88 source lines and 1942 bytes. The report was derived only from the listed source file, treating compiletest comments and crate attributes as part of the source contract.
