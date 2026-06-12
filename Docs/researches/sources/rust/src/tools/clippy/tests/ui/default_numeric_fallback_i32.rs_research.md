# Research: sources/rust/src/tools/clippy/tests/ui/default_numeric_fallback_i32.rs

## Purpose
This Clippy UI test exercises `default_numeric_fallback` for unsuffixed literals that type-infer to `i32`, separating true fallback cases from literals constrained by type annotations, casts, macros, and context.

## Important APIs/Data Structures
functions: `test`, `ret_i32`, `concrete_arg`, `generic_arg`, `internal`, `external`, `check_expect_suppression`, `ret_if_i32`, `ret_i32_tuple`, `ret_stmt`, and 3 more. structs: `ConcreteStruct`, `GenericStruct`, `StructForMethodCallTest`, `Foo`. enums: `ConcreteEnum`, `GenericEnum`. impls: `StructForMethodCallTest`, `Foo`.

## Control Flow
`main` is the primary execution/compilation surface; it constructs small expressions that the lint pass visits during type checking and lint emission. Helper/test functions such as `test`, `ret_i32`, `concrete_arg`, `generic_arg`, `internal`, `external`, `check_expect_suppression`, `ret_if_i32`, and 4 more isolate individual trigger shapes. Modules `basic_expr`, `nested_local`, `function_def`, `function_calls`, `struct_ctor`, `enum_ctor`, `method_calls`, `in_macro`, and 2 more group related examples and keep similarly named items from colliding. Macro expansion is part of the flow; the fixture distinguishes spans originating in the test file from spans supplied by helper macros. Branching constructs provide type/context variation and ensure diagnostics are attached to the intended expression arms.

## Dependencies
`proc_macros`, `use proc_macros::{external, inline_macros}`, `use super::*`. Lints explicitly involved include `default_numeric_fallback`, `never_loop`, `no_effect`, `unnecessary_operation`, `branches_sharing_code`, `let_unit_value`, `let_with_type_underscore`, `useless_vec`, `exhaustive_structs`.

## Integration Points
Compiletest directives: `//@aux-build:proc_macros.rs`. Lint configuration is declared through `warn(clippy::default_numeric_fallback)`, `allow(unused,
    clippy::never_loop,
    clippy::no_effect,
    clippy::unnecessary_operation,
    clippy::branches_sharing_code,
    clippy::let_unit_value,
    clippy::let_with_type_underscore)`, `expect(clippy::default_numeric_fallback)`, `allow(clippy::useless_vec)`, `allow(non_upper_case_globals, clippy::exhaustive_structs)`. Expected diagnostics are embedded with compiletest `//~` annotations (28 marker lines). It integrates with Clippy through the UI test harness, where the Rust source plus expected stderr/output files define the contract for lint behavior.

## Risks
Macro hygiene and expansion spans can move diagnostics or suppress suggestions if the lint starts treating generated code differently. Floating-point examples are sensitive to type inference, literal suffixes, and target-specific formatting of diagnostics.

## Test/Build Signals
Auxiliary build directives bring helper crates into the UI test environment. The strongest build signal is the presence of 28 expected diagnostic marker lines.

## Source Notes
The fixture has 286 source lines and 7701 bytes. The report was derived only from the listed source file, treating compiletest comments and crate attributes as part of the source contract.
