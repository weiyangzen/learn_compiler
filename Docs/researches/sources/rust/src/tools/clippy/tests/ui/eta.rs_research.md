# Research: sources/rust/src/tools/clippy/tests/ui/eta.rs

## Purpose
This Clippy UI test fixture targets closures equivalent to directly passing a function, redundant closure for method calls, needless borrow. It encodes positive and negative examples as compiletest diagnostics so lint changes can be compared against expected output.

## Important APIs/Data Structures
functions: `main`, `test`, `trait_foo`, `trait_foo_ref`, `foo`, `foo_unsafe`, `deref`, `test_redundant_closures_containing_method_calls`, `test_different_borrow_levels`, `issue14096`, and 63 more. structs: `TestStruct`, `Thunk`, `Bar`, `A`, `B`, `S`, `Foo`, `Baz`, `Test`, `Outer`. enums: `MyError`. traits: `TestTrait`, `Trait`, `Issue16360`. impls: `std::ops::Deref for Bar`, `From<&A> for B`, `dyn TestTrait + '_`, `S`, `Test`, `Outer`, `Deref for Foo`, `Deref for Bar`. macros: `mac`, `closure_mac`.

## Control Flow
`main` is the primary execution/compilation surface; it constructs small expressions that the lint pass visits during type checking and lint emission. Helper/test functions such as `test`, `trait_foo`, `trait_foo_ref`, `foo`, `foo_unsafe`, `deref`, `test_redundant_closures_containing_method_calls`, `test_different_borrow_levels`, and 63 more isolate individual trigger shapes. Modules `type_param_bound`, `bind_by_ref`, `issue_10854`, `test_mod`, `a`, `b`, `c`, `d`, and 2 more group related examples and keep similarly named items from colliding. Macro expansion is part of the flow; the fixture distinguishes spans originating in the test file from spans supplied by helper macros. Loop constructs are present to expose iterator, counter, or empty-loop behavior to the lint pass.

## Dependencies
`use std::path::{Path, PathBuf}`, `use std::ops::Deref`, `use std::cell::LazyCell`. Lints explicitly involved include `redundant_closure`, `redundant_closure_for_method_calls`, `needless_borrow`, `needless_option_as_deref`, `needless_pass_by_value`, `no_effect`, `option_map_unit_fn`, `redundant_closure_call`, `uninlined_format_args`, `useless_vec`, `unnecessary_map_on_constructor`, `needless_lifetimes`, and 1 more.

## Integration Points
Compiletest directives: `//@require-annotations-for-level: ERROR`. Lint configuration is declared through `warn(clippy::redundant_closure, clippy::redundant_closure_for_method_calls)`, `allow(clippy::needless_borrow,
    clippy::needless_option_as_deref,
    clippy::needless_pass_by_value,
    clippy::no_effect,
    clippy::option_map_unit_fn,
    clippy::redundant_closure_call,
    clippy::uninlined_format_args,
    clippy::useless_vec,
    clippy::unnecessary_map_on_constructor,
    clippy::needless_lifetimes,
    clippy::unnecessary_option_map_or_else)`, `expect(clippy::redundant_closure)`, `expect(clippy::redundant_closure_for_method_calls)`. Expected diagnostics are embedded with compiletest `//~` annotations (48 marker lines). It integrates with Clippy through the UI test harness, where the Rust source plus expected stderr/output files define the contract for lint behavior.

## Risks
Macro hygiene and expansion spans can move diagnostics or suppress suggestions if the lint starts treating generated code differently. Documentation parsing depends on Markdown and rustdoc interpretation, so whitespace and link syntax are semantically important.

## Test/Build Signals
The strongest build signal is the presence of 48 expected diagnostic marker lines.

## Source Notes
The fixture has 664 source lines and 15924 bytes. The report was derived only from the listed source file, treating compiletest comments and crate attributes as part of the source contract.
