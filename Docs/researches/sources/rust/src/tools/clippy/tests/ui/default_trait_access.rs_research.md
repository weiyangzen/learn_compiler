# Research: sources/rust/src/tools/clippy/tests/ui/default_trait_access.rs

## Purpose
This Clippy UI test fixture targets calls to `Default::default` through the trait instead of the concrete type, uninlined format args. It encodes positive and negative examples as compiletest diagnostics so lint changes can be compared against expected output.

## Important APIs/Data Structures
functions: `main`, `make_t_badly`, `make_t_nicely`. structs: `DefaultFactory`, `DerivedDefault`, `GenericDerivedDefault`, `TupleDerivedDefault`, `ArrayDerivedDefault`, `TupleStructDerivedDefault`, `UpdateSyntax`. impls: `DefaultFactory`. derives under test: `Debug`, `Default`.

## Control Flow
`main` is the primary execution/compilation surface; it constructs small expressions that the lint pass visits during type checking and lint emission. Helper/test functions such as `make_t_badly`, `make_t_nicely` isolate individual trigger shapes.

## Dependencies
`proc_macros`, `use proc_macros::with_span`, `use std::default::Default as D2`, `use std::{default, string}`. Lints explicitly involved include `default_trait_access`, `uninlined_format_args`.

## Integration Points
Compiletest directives: `//@aux-build: proc_macros.rs`. Lint configuration is declared through `deny(clippy::default_trait_access)`, `expect(clippy::uninlined_format_args)`. Expected diagnostics are embedded with compiletest `//~` annotations (8 marker lines). It integrates with Clippy through the UI test harness, where the Rust source plus expected stderr/output files define the contract for lint behavior.

## Risks
Macro hygiene and expansion spans can move diagnostics or suppress suggestions if the lint starts treating generated code differently.

## Test/Build Signals
Auxiliary build directives bring helper crates into the UI test environment. The strongest build signal is the presence of 8 expected diagnostic marker lines.

## Source Notes
The fixture has 111 source lines and 2583 bytes. The report was derived only from the listed source file, treating compiletest comments and crate attributes as part of the source contract.
