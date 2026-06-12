# Research: sources/rust/src/tools/clippy/tests/ui/same_functions_in_if_condition.rs
## Purpose
- This source is a focused Clippy UI coverage for `same_functions_in_if_condition`. It is part of the Clippy UI-test corpus and encodes both lint-triggering examples and non-triggering boundary cases in normal Rust source form.
- Representative expectations: line 34 expects `same_functions_in_if_condition` near `if function() {`; line 39 expects `same_functions_in_if_condition` near `if fn_arg(a) {`; line 44 expects `same_functions_in_if_condition` near `if obj.method() {`; line 49 expects `same_functions_in_if_condition` near `if obj.method_arg(a) {`.

## Important APIs/Data Structures
- Primary lint surface: `same_functions_in_if_condition`.
- Suppressed helper lints: `if_same_then_else`, `ifs_same_cond`, `uninlined_format_args`.
- Imports and external crates: `use std::marker::ConstParamTy`.
- Defined functions, types, constants, or macros include `function`, `fn_arg`, `method`, `method_arg`, `ifs_same_cond_fn`, `main`, `generic`, `Struct`, `E`.
- Important APIs and operations exercised include `function`, `fn_arg`, `method`, `method_arg`, `ifs_same_cond_fn`, `obj.method`, `obj.method_arg`, `v.pop`, `is_none`, `v.len`, `main`, `condition`, `cfg!`, `println!`.

## Control Flow
- Top-level flow is organized around ``function`, `fn_arg`, `method`, `method_arg`, `ifs_same_cond_fn`, `generic`` plus `main` or compile-only entry points.
- Expected diagnostics are anchored with `//~` markers immediately after or near the expressions under test.

## Dependencies
- Rust dependencies are visible through imports: `use std::marker::ConstParamTy`.

## Integration Points
- Integrated through Clippy compiletest UI discovery by its path under `src/tools/clippy/tests/ui`.
- External surface in this file is limited to `use std::marker::ConstParamTy`.

## Risks
- Macro expansion spans are part of the fixture; moving code across expansion boundaries may create or suppress diagnostics.
- Expected behavior is tied to ``same_functions_in_if_condition``; lint renames or diagnostic wording changes require synchronized UI-output updates.

## Test/Build Signals
- Contains 6 `//~` expectation marker(s) for `same_functions_in_if_condition`.
- Lint levels are declared in-file, so compiletest can run the fixture without relying on global lint configuration.
- A meaningful verification run would execute the Clippy UI test for this source and compare generated stderr/fix output against checked expectations.

