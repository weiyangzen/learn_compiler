# Research: sources/rust/src/tools/clippy/tests/ui/derivable_impls_derive_const.rs

## Purpose
This Clippy UI test fixture targets manual implementations that can be replaced by derives. It encodes positive and negative examples as compiletest diagnostics so lint changes can be compared against expected output.

## Important APIs/Data Structures
functions: `default`, `main`. structs: `Foo`. enums: `Bar`. impls: `const Default for Foo`, `const Default for Bar`. derives under test: `Copy`, `Clone`.

## Control Flow
`main` is the primary execution/compilation surface; it constructs small expressions that the lint pass visits during type checking and lint emission. Modules `issue15493` group related examples and keep similarly named items from colliding. Loop constructs are present to expose iterator, counter, or empty-loop behavior to the lint pass.

## Dependencies
`feature(const_trait_impl)`, `feature(const_default)`, `feature(derive_const)`. Lints explicitly involved include `derivable_impls`.

## Integration Points
Expected diagnostics are embedded with compiletest `//~` annotations (2 marker lines). It integrates with Clippy through the UI test harness, where the Rust source plus expected stderr/output files define the contract for lint behavior.

## Risks
Nightly feature gates make the fixture sensitive to Rust feature stabilization or syntax changes.

## Test/Build Signals
The strongest build signal is the presence of 2 expected diagnostic marker lines.

## Source Notes
The fixture has 32 source lines and 541 bytes. The report was derived only from the listed source file, treating compiletest comments and crate attributes as part of the source contract.
