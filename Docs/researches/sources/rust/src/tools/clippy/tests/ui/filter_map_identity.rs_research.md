# Research: sources/rust/src/tools/clippy/tests/ui/filter_map_identity.rs

## Purpose
This Clippy UI test fixture targets needless return, useless vec, `filter_map(identity)` patterns. It encodes positive and negative examples as compiletest diagnostics so lint changes can be compared against expected output.

## Important APIs/Data Structures
functions: `non_copy_vec`, `copy_vec`, `copy_vec_non_inferred`, `opaque`, `main`, `issue12653`. structs: `NonCopy`.

## Control Flow
`main` is the primary execution/compilation surface; it constructs small expressions that the lint pass visits during type checking and lint emission. Helper/test functions such as `non_copy_vec`, `copy_vec`, `copy_vec_non_inferred`, `opaque`, `issue12653` isolate individual trigger shapes. Loop constructs are present to expose iterator, counter, or empty-loop behavior to the lint pass.

## Dependencies
`feature(stmt_expr_attributes)`, `use std::option::Option`, `use std::convert::identity`. Lints explicitly involved include `needless_return`, `useless_vec`, `filter_map_identity`.

## Integration Points
Lint configuration is declared through `allow(unused_imports, clippy::needless_return, clippy::useless_vec)`, `warn(clippy::filter_map_identity)`. Expected diagnostics are embedded with compiletest `//~` annotations (22 marker lines). It integrates with Clippy through the UI test harness, where the Rust source plus expected stderr/output files define the contract for lint behavior.

## Risks
Nightly feature gates make the fixture sensitive to Rust feature stabilization or syntax changes.

## Test/Build Signals
The strongest build signal is the presence of 22 expected diagnostic marker lines.

## Source Notes
The fixture has 104 source lines and 3180 bytes. The report was derived only from the listed source file, treating compiletest comments and crate attributes as part of the source contract.
