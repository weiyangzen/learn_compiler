# Research: sources/rust/src/tools/clippy/tests/ui/entry_unfixable.rs

## Purpose
This Clippy UI test fixture targets needless pass by value, collapsible if, map lookup followed by insert/update instead of Entry API. It encodes positive and negative examples as compiletest diagnostics so lint changes can be compared against expected output.

## Important APIs/Data Structures
functions: `assign`, `issue9925`, `new`, `resolve`, `stack_top`, `main`. structs: `Env`, `Interner`, `VM`. impls: `Env`, `Interner`, `VM`. macros: `m`, `insert`.

## Control Flow
`main` is the primary execution/compilation surface; it constructs small expressions that the lint pass visits during type checking and lint emission. Helper/test functions such as `assign`, `issue9925`, `new`, `resolve`, `stack_top` isolate individual trigger shapes. Modules `issue13306`, `issue9470` group related examples and keep similarly named items from colliding. Macro expansion is part of the flow; the fixture distinguishes spans originating in the test file from spans supplied by helper macros. Branching constructs provide type/context variation and ensure diagnostics are attached to the intended expression arms.

## Dependencies
`use std::collections::HashMap`, `use std::hash::Hash`, `use std::sync::Mutex`. Lints explicitly involved include `needless_pass_by_value`, `collapsible_if`, `map_entry`.

## Integration Points
Lint configuration is declared through `allow(clippy::needless_pass_by_value, clippy::collapsible_if)`, `warn(clippy::map_entry)`. Expected diagnostics are embedded with compiletest `//~` annotations (3 marker lines). It integrates with Clippy through the UI test harness, where the Rust source plus expected stderr/output files define the contract for lint behavior.

## Risks
Macro hygiene and expansion spans can move diagnostics or suppress suggestions if the lint starts treating generated code differently. Rustfix applicability is intentionally constrained; changing suggestions can invalidate the fixture even when lint detection still works.

## Test/Build Signals
The strongest build signal is the presence of 3 expected diagnostic marker lines.

## Source Notes
The fixture has 93 source lines and 2108 bytes. The report was derived only from the listed source file, treating compiletest comments and crate attributes as part of the source contract.
