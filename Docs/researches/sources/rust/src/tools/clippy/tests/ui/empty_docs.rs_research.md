# Research: sources/rust/src/tools/clippy/tests/ui/empty_docs.rs

## Purpose
This Clippy UI test fixture targets empty documentation comments, mixed attributes style. It encodes positive and negative examples as compiletest diagnostics so lint changes can be compared against expected output.

## Important APIs/Data Structures
functions: `warn_about_this`, `this_doesn_warn`, `this_is_fine`, `dont_warn_inner_outer`, `this_is_ok`, `warn`, `dont_warn`, `some`. structs: `Bananas`, `Foo`. enums: `Warn`, `DontWarn`. unions: `Unite`. traits: `NoDoc`.

## Control Flow
Helper/test functions such as `warn_about_this`, `this_doesn_warn`, `this_is_fine`, `dont_warn_inner_outer`, `this_is_ok`, `warn`, `dont_warn`, `some` isolate individual trigger shapes. Modules `outer`, `inner`, `issue_12377` group related examples and keep similarly named items from colliding.

## Dependencies
`feature(extern_types)`, `use proc_macro_attr::with_empty_docs`. Lints explicitly involved include `empty_docs`, `mixed_attributes_style`.

## Integration Points
Compiletest directives: `//@aux-build:proc_macro_attr.rs`. Lint configuration is declared through `warn(clippy::empty_docs)`, `allow(clippy::mixed_attributes_style)`. Expected diagnostics are embedded with compiletest `//~` annotations (9 marker lines). It integrates with Clippy through the UI test harness, where the Rust source plus expected stderr/output files define the contract for lint behavior.

## Risks
Macro hygiene and expansion spans can move diagnostics or suppress suggestions if the lint starts treating generated code differently. Nightly feature gates make the fixture sensitive to Rust feature stabilization or syntax changes. Documentation parsing depends on Markdown and rustdoc interpretation, so whitespace and link syntax are semantically important.

## Test/Build Signals
Auxiliary build directives bring helper crates into the UI test environment. The strongest build signal is the presence of 9 expected diagnostic marker lines.

## Source Notes
The fixture has 95 source lines and 1434 bytes. The report was derived only from the listed source file, treating compiletest comments and crate attributes as part of the source contract.
