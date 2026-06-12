# Research: sources/rust/src/tools/clippy/tests/ui/derivable_impls.rs

## Purpose
This Clippy UI test fixture targets manual implementations that can be replaced by derives. It encodes positive and negative examples as compiletest diagnostics so lint changes can be compared against expected output.

## Important APIs/Data Structures
functions: `default`, `new`, `main`. structs: `FooDefault`, `TupleDefault`, `FooND1`, `FooND2`, `FooNDNew`, `FooNDVec`, `StrDefault`, `AlreadyDerived`, `X`, `Y`, and 20 more. enums: `IntOrString`, `SimpleEnum`, `NonExhaustiveEnum`, `Bar`. traits: `T`. impls: `std::default::Default for FooDefault<'_>`, `std::default::Default for TupleDefault`, `std::default::Default for FooND1`, `std::default::Default for FooND2`, `FooNDNew`, `Default for FooNDNew`, `Default for FooNDVec`, `Default for StrDefault<'_>`, `Default for X`, `Default for Y`, and 24 more. macros: `mac`. derives under test: `Default`, `Copy`, `Clone`.

## Control Flow
`main` is the primary execution/compilation surface; it constructs small expressions that the lint pass visits during type checking and lint emission. Helper/test functions such as `new` isolate individual trigger shapes. Modules `issue10158`, `issue11368`, `issue15493`, `issue15536` group related examples and keep similarly named items from colliding. Macro expansion is part of the flow; the fixture distinguishes spans originating in the test file from spans supplied by helper macros. Loop constructs are present to expose iterator, counter, or empty-loop behavior to the lint pass.

## Dependencies
`feature(const_trait_impl)`, `feature(const_default)`, `use std::collections::HashMap`. Lints explicitly involved include `derivable_impls`.

## Integration Points
Expected diagnostics are embedded with compiletest `//~` annotations (12 marker lines). It integrates with Clippy through the UI test harness, where the Rust source plus expected stderr/output files define the contract for lint behavior.

## Risks
Macro hygiene and expansion spans can move diagnostics or suppress suggestions if the lint starts treating generated code differently. Nightly feature gates make the fixture sensitive to Rust feature stabilization or syntax changes. Documentation parsing depends on Markdown and rustdoc interpretation, so whitespace and link syntax are semantically important.

## Test/Build Signals
The strongest build signal is the presence of 12 expected diagnostic marker lines.

## Source Notes
The fixture has 440 source lines and 7523 bytes. The report was derived only from the listed source file, treating compiletest comments and crate attributes as part of the source contract.
