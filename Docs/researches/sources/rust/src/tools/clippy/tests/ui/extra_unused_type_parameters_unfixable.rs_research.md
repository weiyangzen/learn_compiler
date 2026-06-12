# Research: sources/rust/src/tools/clippy/tests/ui/extra_unused_type_parameters_unfixable.rs

## Purpose
This Clippy UI test fixture targets unused type parameters. It encodes positive and negative examples as compiletest diagnostics so lint changes can be compared against expected output.

## Important APIs/Data Structures
functions: `unused_where_clause`, `unused_multi_where_clause`, `unused_all_where_clause`, `main`.

## Control Flow
`main` is the primary execution/compilation surface; it constructs small expressions that the lint pass visits during type checking and lint emission. Helper/test functions such as `unused_where_clause`, `unused_multi_where_clause`, `unused_all_where_clause` isolate individual trigger shapes.

## Dependencies
None visible in the fixture. Lints explicitly involved include `extra_unused_type_parameters`.

## Integration Points
Lint configuration is declared through `warn(clippy::extra_unused_type_parameters)`. Expected diagnostics are embedded with compiletest `//~` annotations (3 marker lines). It integrates with Clippy through the UI test harness, where the Rust source plus expected stderr/output files define the contract for lint behavior.

## Risks
Rustfix applicability is intentionally constrained; changing suggestions can invalidate the fixture even when lint detection still works.

## Test/Build Signals
The strongest build signal is the presence of 3 expected diagnostic marker lines.

## Source Notes
The fixture has 27 source lines and 454 bytes. The report was derived only from the listed source file, treating compiletest comments and crate attributes as part of the source contract.
