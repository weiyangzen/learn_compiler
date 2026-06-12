# Research: sources/rust/tests/run-make/c-link-to-rust-va-list-fn/checkrust.rs

## Purpose

`sources/rust/tests/run-make/c-link-to-rust-va-list-fn/checkrust.rs` is a Rust input crate or module for the `c-link-to-rust-va-list-fn` compiler integration scenario. It provides the codegen, linker, ABI, Cargo, sanitizer, autodiff, or target-specific behavior exercised by the adjacent recipe.

## Important APIs and Data Structures

- Rust items include function `compare_c_str`, function `check_list_0`, function `check_list_1`, function `check_list_2`, function `check_list_copy_0`, function `check_varargs_0`, function `check_varargs_1`, function `check_varargs_2`, function `check_varargs_3`, function `check_varargs_4`.
- Attributes include `unsafe(no_mangle)`.
- Imports include `core::ffi::{CStr, VaList, c_char, c_double, c_int, c_long, c_longlong}`.
- Macro calls include `if!`, `continue_if!`.

## Control Flow

The file is compiled as a library, dependency, or auxiliary crate. The run-make recipe or Cargo scenario compiles it with specific flags, links it with adjacent artifacts when needed, and then executes or inspects the result.

## Dependencies

Dependencies are `c_variadic`, the Rust standard/core/alloc crates visible from the target, adjacent native or Rust files in the same scenario, and rustc flags supplied by the recipe.

## Integration Points

It integrates with compiletest through neighboring `rmake.rs` files or Cargo manifests. Exported symbols, crate names, panic strategy, target triples, and attributes are part of the contract with the harness.

## Risks

Risks include changing symbol names, crate attributes, feature gates, panic/allocator assumptions, or type layouts in a way that makes the integration recipe test a different behavior than intended.

## Test and Build Signals

Signals are successful compilation of `checkrust.rs` under the recipe's flags, expected execution or failure mode, and matching stdout/stderr, object metadata, or linker behavior asserted by the surrounding test.
