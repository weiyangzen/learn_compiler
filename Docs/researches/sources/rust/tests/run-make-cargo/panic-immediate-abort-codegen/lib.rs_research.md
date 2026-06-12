# Research: sources/rust/tests/run-make-cargo/panic-immediate-abort-codegen/lib.rs

## Purpose

`sources/rust/tests/run-make-cargo/panic-immediate-abort-codegen/lib.rs` is a Rust input crate or module for the `panic-immediate-abort-codegen` compiler integration scenario. It provides the codegen, linker, ABI, Cargo, sanitizer, autodiff, or target-specific behavior exercised by the adjacent recipe.

## Important APIs and Data Structures

- Rust items include function `panic_noarg`, function `panic_str`, function `bounds_check`, function `str_bounds_check`, function `unsigned_integer_div`, function `refcell_already_borrowed`.
- Attributes include `unsafe(no_mangle)`.
- Macro calls include `panic!`.

## Control Flow

The file is compiled as a library, dependency, or auxiliary crate. The run-make recipe or Cargo scenario compiles it with specific flags, links it with adjacent artifacts when needed, and then executes or inspects the result.

## Dependencies

Dependencies are no explicit crate-level feature gate, the Rust standard/core/alloc crates visible from the target, adjacent native or Rust files in the same scenario, and rustc flags supplied by the recipe.

## Integration Points

It integrates with compiletest through neighboring `rmake.rs` files or Cargo manifests. Exported symbols, crate names, panic strategy, target triples, and attributes are part of the contract with the harness.

## Risks

Risks include changing symbol names, crate attributes, feature gates, panic/allocator assumptions, or type layouts in a way that makes the integration recipe test a different behavior than intended.

## Test and Build Signals

Signals are successful compilation of `lib.rs` under the recipe's flags, expected execution or failure mode, and matching stdout/stderr, object metadata, or linker behavior asserted by the surrounding test.
