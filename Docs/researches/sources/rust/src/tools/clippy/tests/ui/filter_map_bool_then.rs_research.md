# Research: sources/rust/src/tools/clippy/tests/ui/filter_map_bool_then.rs

## Purpose
This Clippy UI test fixture targets clone on copy, map identity, unnecessary lazy evaluations. It encodes positive and negative examples as compiletest diagnostics so lint changes can be compared against expected output.

## Important APIs/Data Structures
functions: `main`, `issue11309`, `issue11503`, `deref`, `issue15047`. structs: `NonCopy`, `DerefToBool`. enums: `MyEnum`. impls: `std::ops::Deref for DerefToBool`. macros: `foo`. derives under test: `Clone`, `PartialEq`, `Copy`.

## Control Flow
`main` is the primary execution/compilation surface; it constructs small expressions that the lint pass visits during type checking and lint emission. Helper/test functions such as `issue11309`, `issue11503`, `deref`, `issue15047` isolate individual trigger shapes. Macro expansion is part of the flow; the fixture distinguishes spans originating in the test file from spans supplied by helper macros. Loop constructs are present to expose iterator, counter, or empty-loop behavior to the lint pass. Branching constructs provide type/context variation and ensure diagnostics are attached to the intended expression arms.

## Dependencies
`proc_macros`, `standard library APIs`. Lints explicitly involved include `clone_on_copy`, `map_identity`, `unnecessary_lazy_evaluations`, `unnecessary_filter_map`, `filter_map_bool_then`.

## Integration Points
Compiletest directives: `//@aux-build:proc_macros.rs`. Lint configuration is declared through `allow(clippy::clone_on_copy,
    clippy::map_identity,
    clippy::unnecessary_lazy_evaluations,
    clippy::unnecessary_filter_map,
    unused)`, `warn(clippy::filter_map_bool_then)`. Expected diagnostics are embedded with compiletest `//~` annotations (11 marker lines). It integrates with Clippy through the UI test harness, where the Rust source plus expected stderr/output files define the contract for lint behavior.

## Risks
Macro hygiene and expansion spans can move diagnostics or suppress suggestions if the lint starts treating generated code differently.

## Test/Build Signals
Auxiliary build directives bring helper crates into the UI test environment. The strongest build signal is the presence of 11 expected diagnostic marker lines.

## Source Notes
The fixture has 112 source lines and 3697 bytes. The report was derived only from the listed source file, treating compiletest comments and crate attributes as part of the source contract.
