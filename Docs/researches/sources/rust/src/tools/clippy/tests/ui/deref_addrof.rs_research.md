# Research: sources/rust/src/tools/clippy/tests/ui/deref_addrof.rs

## Purpose
This Clippy UI test fixture targets explicit dereferences covered by auto-deref, return self not must use, useless vec. It encodes positive and negative examples as compiletest diagnostics so lint changes can be compared against expected output.

## Important APIs/Data Structures
functions: `get_number`, `get_reference`, `main`, `issue14386`. structs: `Data`, `M`. unions: `DataWithPadding`. macros: `mac`. derives under test: `Copy`, `Clone`.

## Control Flow
`main` is the primary execution/compilation surface; it constructs small expressions that the lint pass visits during type checking and lint emission. Helper/test functions such as `get_number`, `get_reference`, `issue14386` isolate individual trigger shapes. Macro expansion is part of the flow; the fixture distinguishes spans originating in the test file from spans supplied by helper macros. Loop constructs are present to expose iterator, counter, or empty-loop behavior to the lint pass.

## Dependencies
`use std::mem::ManuallyDrop`, `core APIs`. Lints explicitly involved include `explicit_auto_deref`, `return_self_not_must_use`, `useless_vec`, `deref_addrof`, `double_parens`.

## Integration Points
Lint configuration is declared through `allow(dangerous_implicit_autorefs,
    clippy::explicit_auto_deref,
    clippy::return_self_not_must_use,
    clippy::useless_vec)`, `warn(clippy::deref_addrof)`, `allow(clippy::double_parens)`. Expected diagnostics are embedded with compiletest `//~` annotations (18 marker lines). It integrates with Clippy through the UI test harness, where the Rust source plus expected stderr/output files define the contract for lint behavior.

## Risks
Macro hygiene and expansion spans can move diagnostics or suppress suggestions if the lint starts treating generated code differently.

## Test/Build Signals
The strongest build signal is the presence of 18 expected diagnostic marker lines.

## Source Notes
The fixture has 130 source lines and 2815 bytes. The report was derived only from the listed source file, treating compiletest comments and crate attributes as part of the source contract.
