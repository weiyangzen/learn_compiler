# Research: sources/rust/src/tools/clippy/tests/ui/extra_unused_type_parameters.rs

## Purpose
This Clippy UI test fixture targets needless lifetimes, unused type parameters. It encodes positive and negative examples as compiletest diagnostics so lint changes can be compared against expected output.

## Important APIs/Data Structures
functions: `unused_ty`, `unused_multi`, `unused_with_lt`, `used_ty`, `used_ref`, `used_ret`, `unused_bounded`, `some_unused`, `used_opaque`, `used_ret_opaque`, and 14 more. structs: `S`, `Wrapper`. traits: `Foo`, `Private`. impls: `S`, `Foo for S`. derives under test: `Debug`.

## Control Flow
`main` is the primary execution/compilation surface; it constructs small expressions that the lint pass visits during type checking and lint emission. Helper/test functions such as `unused_ty`, `unused_multi`, `unused_with_lt`, `used_ty`, `used_ref`, `used_ret`, `unused_bounded`, `some_unused`, and 15 more isolate individual trigger shapes. Modules `unexported_trait_bounds`, `private`, `issue10319`, `issue11302` group related examples and keep similarly named items from colliding. Loop constructs are present to expose iterator, counter, or empty-loop behavior to the lint pass. Branching constructs provide type/context variation and ensure diagnostics are attached to the intended expression arms.

## Dependencies
`proc_macros`, `use proc_macros::with_span`, `use std::fmt::Debug`, `use std::marker::PhantomData`. Lints explicitly involved include `needless_lifetimes`, `extra_unused_type_parameters`.

## Integration Points
Compiletest directives: `//@aux-build:proc_macros.rs`. Lint configuration is declared through `allow(unused, clippy::needless_lifetimes)`, `warn(clippy::extra_unused_type_parameters)`. Expected diagnostics are embedded with compiletest `//~` annotations (8 marker lines). It integrates with Clippy through the UI test harness, where the Rust source plus expected stderr/output files define the contract for lint behavior.

## Risks
Macro hygiene and expansion spans can move diagnostics or suppress suggestions if the lint starts treating generated code differently.

## Test/Build Signals
Auxiliary build directives bring helper crates into the UI test environment. The strongest build signal is the presence of 8 expected diagnostic marker lines.

## Source Notes
The fixture has 139 source lines and 2605 bytes. The report was derived only from the listed source file, treating compiletest comments and crate attributes as part of the source contract.
