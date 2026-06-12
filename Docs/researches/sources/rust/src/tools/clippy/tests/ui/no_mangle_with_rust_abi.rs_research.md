# Research: sources/rust/src/tools/clippy/tests/ui/no_mangle_with_rust_abi.rs

## Purpose

This is a Clippy UI test for `no_mangle_with_rust_abi` (`#[no_mangle]` exports that still use Rust ABI). It creates focused Rust snippets whose diagnostics are checked by compiletest; the source contains 6 expected diagnostic annotations marking where the lint should or should not fire.

## Important APIs/Data Structures

Primary lint target(s): `no_mangle_with_rust_abi`. Functions and methods exercised: `rust_abi_fn_one`, `rust_abi_fn_two`, `rust_abi_fn_three`, `rust_abi_fn_four`, `rust_abi_multiline_function_really_long_name_to_overflow_args_to_multiple_lines`, `rust_abi_fn_explicit_opt_in`, `rust_abi_fn_again`, `c_abi_fn`, `c_abi_fn_again`, `c_abi_in_block`, `with_some_fn_around`, `main`. Local data types and modules: structs none; enums none; traits none; modules `r`. Notable method or associated-call surface: no method-heavy API surface.

## Control Flow

`main` drives the scenarios. The fixture combines positive cases marked with `//~` annotations and nearby negative cases that should compile without lint output. Control constructs present in the file include only straight-line declarations, and the test relies on compiletest comparing 6 annotated diagnostic sites with Clippy output.

## Dependencies

Imports and extern crates: none beyond the Rust prelude. Compiletest directives: `//@no-rustfix: overlapping suggestions`. Crate-level attributes configure `allow(unused)`, `warn(clippy::no_mangle_with_rust_abi)`.

## Integration Points

The file integrates with Clippy's UI-test harness as a source fixture under `tests/ui`; diagnostics for `no_mangle_with_rust_abi` are validated against generated stderr and, where applicable, rustfix output. It uses the default UI-test edition unless overridden by directives. Auxiliary build integration is not required; rustfix policy is `//@no-rustfix: overlapping suggestions`.

## Risks

For `no_mangle_with_rust_abi`, the fixture intentionally includes cases where automated suggestions should be withheld or marked non-machine-applicable; macro expansion and source-span ownership can change whether Clippy should lint or suggest edits; unsafe or ABI-sensitive snippets make semantic preservation more important than style simplification. The report should be read as test-surface documentation, not as a full implementation description of the lint pass.

## Test/Build Signals

Useful signals are successful compilation under Clippy's UI harness, stable diagnostic locations for 6 `//~` annotations, and unchanged stderr/fixed-output expectations. The file has a `main` entry point; directive coverage is `//@no-rustfix: overlapping suggestions`. Annotation-like diagnostic comments counted: 6.
