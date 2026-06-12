# Research: sources/rust/tests/debuginfo/function-names.rs

## Purpose
This Rust source is a debuginfo test focused on function arguments, calls, names, and stepping. It builds a small executable with known values and debugger directives so GDB, LLDB, and/or CDB can verify emitted type metadata, variable locations, stepping behavior, and value formatting.

## Important APIs/Data Structures
- Types and traits under test: `TestStruct1`, `TestTrait1`, `TestStruct2`, `TestTrait2`, `GenericStruct`, `TestTrait3`, `AssocType`
- Functions and entry points: `main`, `trait_function`, `impl_function`, `trait_function3`, `generic_func`, `const_generic_fn_bool`, `const_generic_fn_non_int`, `const_generic_fn_signed_int`, `const_generic_fn_unsigned_int`
- Macros under test: No local `macro_rules!` definitions are declared.
- Notable locals/constants: `_`, `closure`, `coroutine`
- Feature/representation attributes: `adt_const_params`, `coroutines`, `coroutine_trait`, `stmt_expr_attributes`

## Control Flow
Execution calls the target function or method with deterministic arguments, stops inside the callee or near the call site, and debugger commands inspect arguments, receiver values, frame names, and prologue/stepping locations.

## Dependencies
The file depends on Rust test harness directives in `//@` comments, compiler flags `-g`, GDB command/check support, CDB/Windows debugger command/check support, disabled Rust GDB pretty-printers to inspect raw compiler debuginfo, backend-specific exclusions. Runtime dependencies are intentionally minimal; most assertions are made by debugger commands rather than Rust assertions.

## Integration Points
It integrates with the compiler debuginfo UI-test runner through compile directives, breakpoint comments (0 markers), and debugger check lines. Active debugger surfaces: GDB (6 commands), CDB (7 commands).

## Risks
The main risks are debugger-output brittleness, target ABI differences, optimization effects on local locations, and source-span changes that move breakpoints or prologue boundaries without changing program behavior.

## Test/Build Signals
Expected signal is successful compilation under the listed directives and passing debugger transcript checks. File size is 204 lines; directive summary includes 6 GDB, 0 LLDB, and 7 CDB commands. Relevant gates/exclusions: min-gdb-version:10.1, compile-flags:-g, ignore-backends:gcc.
