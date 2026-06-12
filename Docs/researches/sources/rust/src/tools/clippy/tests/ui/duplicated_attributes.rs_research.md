# Research: sources/rust/src/tools/clippy/tests/ui/duplicated_attributes.rs

## Purpose
This Clippy UI test fixture targets duplicated attributes on the same item. It encodes positive and negative examples as compiletest diagnostics so lint changes can be compared against expected output.

## Important APIs/Data Structures
functions: `foo`, `bar`, `babar`, `duplicate_reason`, `main`. traits: `Abc`.

## Control Flow
`main` is the primary execution/compilation surface; it constructs small expressions that the lint pass visits during type checking and lint emission. Helper/test functions such as `foo`, `bar`, `babar`, `duplicate_reason` isolate individual trigger shapes. Loop constructs are present to expose iterator, counter, or empty-loop behavior to the lint pass.

## Dependencies
`proc_macro_attr`, `feature(rustc_attrs)`. Lints explicitly involved include `duplicated_attributes`.

## Integration Points
Compiletest directives: `//@aux-build:proc_macro_attr.rs`. Lint configuration is declared through `warn(clippy::duplicated_attributes, clippy::duplicated_attributes)`. Expected diagnostics are embedded with compiletest `//~` annotations (3 marker lines). It integrates with Clippy through the UI test harness, where the Rust source plus expected stderr/output files define the contract for lint behavior.

## Risks
Macro hygiene and expansion spans can move diagnostics or suppress suggestions if the lint starts treating generated code differently. Nightly feature gates make the fixture sensitive to Rust feature stabilization or syntax changes.

## Test/Build Signals
Auxiliary build directives bring helper crates into the UI test environment. The strongest build signal is the presence of 3 expected diagnostic marker lines. Explicit compiletest severity markers appear 3 times.

## Source Notes
The fixture has 34 source lines and 1031 bytes. The report was derived only from the listed source file, treating compiletest comments and crate attributes as part of the source contract.
