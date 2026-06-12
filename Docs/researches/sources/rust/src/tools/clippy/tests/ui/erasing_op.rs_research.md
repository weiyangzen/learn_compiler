# Research: sources/rust/src/tools/clippy/tests/ui/erasing_op.rs

## Purpose
This Clippy UI test fixture targets no effect, arithmetic operations that always erase a value. It encodes positive and negative examples as compiletest diagnostics so lint changes can be compared against expected output.

## Important APIs/Data Structures
functions: `mul`, `test`, `main`. structs: `Length`, `Meter`, `Vec1`. impls: `core::ops::Mul<Meter> for u8`, `core::ops::Mul<Vec1> for i32`, `core::ops::Mul<i32> for Vec1`. derives under test: `Clone`, `Default`, `PartialEq`, `Eq`, `Hash`.

## Control Flow
`main` is the primary execution/compilation surface; it constructs small expressions that the lint pass visits during type checking and lint emission. Helper/test functions such as `mul`, `test` isolate individual trigger shapes. Loop constructs are present to expose iterator, counter, or empty-loop behavior to the lint pass.

## Dependencies
`core APIs`. Lints explicitly involved include `no_effect`, `erasing_op`.

## Integration Points
Lint configuration is declared through `allow(clippy::no_effect)`, `warn(clippy::erasing_op)`. Expected diagnostics are embedded with compiletest `//~` annotations (5 marker lines). It integrates with Clippy through the UI test harness, where the Rust source plus expected stderr/output files define the contract for lint behavior.

## Risks
The main risk is losing diagnostic coverage by simplifying examples, moving spans, or changing lint levels without updating expected UI output.

## Test/Build Signals
The strongest build signal is the presence of 5 expected diagnostic marker lines.

## Source Notes
The fixture has 52 source lines and 895 bytes. The report was derived only from the listed source file, treating compiletest comments and crate attributes as part of the source contract.
