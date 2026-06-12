# Research: sources/rust/src/tools/clippy/tests/ui/empty_structs_with_brackets.rs

## Purpose
This Clippy UI test fixture targets structs with empty field brackets. It encodes positive and negative examples as compiletest diagnostics so lint changes can be compared against expected output.

## Important APIs/Data Structures
functions: `main`, `foo`. structs: `MyEmptyStruct`, `MyEmptyTupleStruct`, `MyCfgStruct`, `MyCfgTupleStruct`, `MyStruct`, `MyTupleStruct`, `MySingleTupleStruct`, `MyUnitLikeStruct`, `Foo`. traits: `Bar`. macros: `empty_struct`.

## Control Flow
`main` is the primary execution/compilation surface; it constructs small expressions that the lint pass visits during type checking and lint emission. Helper/test functions such as `foo` isolate individual trigger shapes. Modules `issue15349` group related examples and keep similarly named items from colliding. Macro expansion is part of the flow; the fixture distinguishes spans originating in the test file from spans supplied by helper macros. Loop constructs are present to expose iterator, counter, or empty-loop behavior to the lint pass.

## Dependencies
None visible in the fixture. Lints explicitly involved include `empty_structs_with_brackets`.

## Integration Points
Lint configuration is declared through `warn(clippy::empty_structs_with_brackets)`. Expected diagnostics are embedded with compiletest `//~` annotations (3 marker lines). It integrates with Clippy through the UI test harness, where the Rust source plus expected stderr/output files define the contract for lint behavior.

## Risks
Macro hygiene and expansion spans can move diagnostics or suppress suggestions if the lint starts treating generated code differently.

## Test/Build Signals
The strongest build signal is the presence of 3 expected diagnostic marker lines.

## Source Notes
The fixture has 48 source lines and 1054 bytes. The report was derived only from the listed source file, treating compiletest comments and crate attributes as part of the source contract.
