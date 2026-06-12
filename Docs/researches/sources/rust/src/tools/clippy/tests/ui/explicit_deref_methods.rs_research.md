# Research: sources/rust/src/tools/clippy/tests/ui/explicit_deref_methods.rs

## Purpose
This Clippy UI test fixture targets explicit `deref`/`deref_mut` method calls, borrow deref ref, immediate dereference-of-address patterns. It encodes positive and negative examples as compiletest diagnostics so lint changes can be compared against expected output.

## Important APIs/Data Structures
functions: `concat`, `just_return`, `deref`, `deref_mut`, `main`. structs: `CustomVec`, `Aaa`, `NoLint`, `Wrapper`, `A`, `AA`, `AB`. impls: `Deref for CustomVec`, `Deref for Aaa`, `DerefMut for Aaa`, `NoLint`, `Deref for Wrapper`, `DerefMut for Wrapper`, `Deref for A`, `Deref for AA`, `DerefMut for AA`, `DerefMut for A`, and 2 more. macros: `expr_deref`. derives under test: `Copy`, `Clone`.

## Control Flow
`main` is the primary execution/compilation surface; it constructs small expressions that the lint pass visits during type checking and lint emission. Helper/test functions such as `concat`, `just_return`, `deref`, `deref_mut` isolate individual trigger shapes. Modules `issue_15392` group related examples and keep similarly named items from colliding. Macro expansion is part of the flow; the fixture distinguishes spans originating in the test file from spans supplied by helper macros. Loop constructs are present to expose iterator, counter, or empty-loop behavior to the lint pass. Branching constructs provide type/context variation and ensure diagnostics are attached to the intended expression arms.

## Dependencies
`proc_macros`, `use std::ops::{Deref, DerefMut}`. Lints explicitly involved include `explicit_deref_methods`, `borrow_deref_ref`, `deref_addrof`, `explicit_auto_deref`, `needless_borrow`, `no_effect`, `useless_borrows_in_formatting`, `uninlined_format_args`, `unnecessary_literal_unwrap`, `match_single_binding`.

## Integration Points
Compiletest directives: `//@aux-build:proc_macros.rs`. Lint configuration is declared through `warn(clippy::explicit_deref_methods)`, `allow(clippy::borrow_deref_ref,
    clippy::deref_addrof,
    clippy::explicit_auto_deref,
    clippy::needless_borrow,
    clippy::no_effect,
    clippy::useless_borrows_in_formatting,
    clippy::uninlined_format_args,
    clippy::unnecessary_literal_unwrap,
    noop_method_call,
    suspicious_double_ref_op)`, `allow(clippy::match_single_binding)`. Expected diagnostics are embedded with compiletest `//~` annotations (13 marker lines). It integrates with Clippy through the UI test harness, where the Rust source plus expected stderr/output files define the contract for lint behavior.

## Risks
Macro hygiene and expansion spans can move diagnostics or suppress suggestions if the lint starts treating generated code differently.

## Test/Build Signals
Auxiliary build directives bring helper crates into the UI test environment. The strongest build signal is the presence of 13 expected diagnostic marker lines.

## Source Notes
The fixture has 272 source lines and 7212 bytes. The report was derived only from the listed source file, treating compiletest comments and crate attributes as part of the source contract.
