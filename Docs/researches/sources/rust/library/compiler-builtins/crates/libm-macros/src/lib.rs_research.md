# Research: sources/rust/library/compiler-builtins/crates/libm-macros/src/lib.rs

## Purpose

This is the proc-macro crate entry point, exposing enum-generation attributes and the `for_each_function!` macro that expands a callback once for each selected operation.

## Important APIs/Data Structures

Public macro APIs are `function_enum`, `base_name_enum`, and `for_each_function`. Internal APIs include `validate`, `expand`, `MacroReplace`, `base_name`, `ty_to_tokens`, and `KNOWN_TYPES` for requested callback fields such as `CFn`, `RustArgs`, and `path`.

## Control Flow

`for_each_function` parses an invocation, structures fields, validates function names and selection options, expands magic `ALL_F16`/`ALL_BUILTINS` match arms, expands `emit_types: all`, then calls `expand`. Expansion builds attributes, optional extra expressions, function-specific expressions with `MACRO_FN_NAME` replacement, type fields, callable paths, and callback macro invocations.

## Dependencies

The file depends on `api-list-common` metadata, local `parse` and `enums` modules, `proc_macro`, `proc_macro2`, `quote`, and `syn` parsing and `VisitMut` APIs.

## Integration Points

This is the compile-time integration layer between the operation catalog and concrete code in tests, benchmarks, wrappers, and CLI utilities.

## Risks

The generated mutable-reference C types include an implicit `'a` lifetime, so callback contexts must define or accept that lifetime. Magic-name replacement only accepts known `MACRO_*` identifiers, and unknown functions or incomplete `fn_extra` matches intentionally become compile errors.

## Test/Build Signals

Integration tests in `tests/basic.rs` cover selection, skipping, attributes, type emission, and magic group expansion. Dependent crates provide additional build coverage whenever their callback macros compile.
