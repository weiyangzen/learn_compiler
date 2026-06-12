# Research: sources/rust/src/tools/clippy/tests/ui/drop_non_drop.rs

## Purpose
This Clippy UI test fixture targets explicit drops of values without custom `Drop` behavior. It encodes positive and negative examples as compiletest diagnostics so lint changes can be compared against expected output.

## Important APIs/Data Structures
functions: `make_result`, `make_result_uninhabited_err`, `must_use`, `drop_generic`, `main`, `drop`. structs: `Foo`, `Bar`, `Baz`. impls: `Drop for Bar`.

## Control Flow
`main` is the primary execution/compilation surface; it constructs small expressions that the lint pass visits during type checking and lint emission. Helper/test functions such as `make_result`, `make_result_uninhabited_err`, `must_use`, `drop_generic`, `drop` isolate individual trigger shapes. Loop constructs are present to expose iterator, counter, or empty-loop behavior to the lint pass.

## Dependencies
`use core::mem::drop`, `standard library APIs`. Lints explicitly involved include `drop_non_drop`.

## Integration Points
Lint configuration is declared through `warn(clippy::drop_non_drop)`. Expected diagnostics are embedded with compiletest `//~` annotations (3 marker lines). It integrates with Clippy through the UI test harness, where the Rust source plus expected stderr/output files define the contract for lint behavior.

## Risks
The main risk is losing diagnostic coverage by simplifying examples, moving spans, or changing lint levels without updating expected UI output.

## Test/Build Signals
The strongest build signal is the presence of 3 expected diagnostic marker lines.

## Source Notes
The fixture has 53 source lines and 867 bytes. The report was derived only from the listed source file, treating compiletest comments and crate attributes as part of the source contract.
