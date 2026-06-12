# Research: sources/rust/src/tools/clippy/tests/ui/enum_glob_use.rs

## Purpose
This Clippy UI test fixture targets glob imports from enum variants. It encodes positive and negative examples as compiletest diagnostics so lint changes can be compared against expected output.

## Important APIs/Data Structures
functions: `blarg`, `main`. enums: `Enum`.

## Control Flow
`main` is the primary execution/compilation surface; it constructs small expressions that the lint pass visits during type checking and lint emission. Helper/test functions such as `blarg` isolate individual trigger shapes. Modules `in_fn_test`, `blurg` group related examples and keep similarly named items from colliding.

## Dependencies
`use std::cmp::Ordering::*`, `use self::Enum::*`, `use crate::Enum::*`. Lints explicitly involved include `enum_glob_use`.

## Integration Points
Lint configuration is declared through `warn(clippy::enum_glob_use)`. Expected diagnostics are embedded with compiletest `//~` annotations (3 marker lines). It integrates with Clippy through the UI test harness, where the Rust source plus expected stderr/output files define the contract for lint behavior.

## Risks
The main risk is losing diagnostic coverage by simplifying examples, moving spans, or changing lint levels without updating expected UI output.

## Test/Build Signals
The strongest build signal is the presence of 3 expected diagnostic marker lines.

## Source Notes
The fixture has 32 source lines and 451 bytes. The report was derived only from the listed source file, treating compiletest comments and crate attributes as part of the source contract.
