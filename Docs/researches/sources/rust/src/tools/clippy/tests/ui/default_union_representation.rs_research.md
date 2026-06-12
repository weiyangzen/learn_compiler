# Research: sources/rust/src/tools/clippy/tests/ui/default_union_representation.rs

## Purpose
This Clippy UI test fixture targets unions without an explicit stable C-compatible representation, repr packed without abi. It encodes positive and negative examples as compiletest diagnostics so lint changes can be compared against expected output.

## Important APIs/Data Structures
functions: `main`. unions: `NoAttribute`, `ReprC`, `ReprPacked`, `ReprCPacked`, `ReprCAlign`, `ReprAlign`, `SingleZST`, `ZSTsAndField1`, `ZSTsAndField2`, `ZSTAndTwoFields`, and 3 more.

## Control Flow
`main` is the primary execution/compilation surface; it constructs small expressions that the lint pass visits during type checking and lint emission.

## Dependencies
`feature(transparent_unions)`. Lints explicitly involved include `default_union_representation`, `repr_packed_without_abi`.

## Integration Points
Lint configuration is declared through `warn(clippy::default_union_representation)`, `allow(clippy::repr_packed_without_abi)`. Expected diagnostics are embedded with compiletest `//~` annotations (4 marker lines). It integrates with Clippy through the UI test harness, where the Rust source plus expected stderr/output files define the contract for lint behavior.

## Risks
Nightly feature gates make the fixture sensitive to Rust feature stabilization or syntax changes.

## Test/Build Signals
The strongest build signal is the presence of 4 expected diagnostic marker lines.

## Source Notes
The fixture has 83 source lines and 1101 bytes. The report was derived only from the listed source file, treating compiletest comments and crate attributes as part of the source contract.
