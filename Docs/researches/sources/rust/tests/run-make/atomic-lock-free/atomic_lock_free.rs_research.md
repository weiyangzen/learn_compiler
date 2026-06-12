# Research: sources/rust/tests/run-make/atomic-lock-free/atomic_lock_free.rs

## Purpose

`sources/rust/tests/run-make/atomic-lock-free/atomic_lock_free.rs` is a Rust input crate or module for the `atomic-lock-free` compiler integration scenario. It provides the codegen, linker, ABI, Cargo, sanitizer, autodiff, or target-specific behavior exercised by the adjacent recipe.

## Important APIs and Data Structures

- Rust items include function `atomic_xadd`, function `atomic_u8`, function `atomic_i8`, function `atomic_u16`, function `atomic_i16`, function `atomic_u32`, function `atomic_i32`, function `atomic_u64`, function `atomic_i64`, function `atomic_u128`.
- Attributes include `unsafe(no_mangle)`.

## Control Flow

The file is compiled as a library, dependency, or auxiliary crate. The run-make recipe or Cargo scenario compiles it with specific flags, links it with adjacent artifacts when needed, and then executes or inspects the result.

## Dependencies

Dependencies are `no_core, intrinsics, lang_items`, `adt_const_params`, the Rust standard/core/alloc crates visible from the target, adjacent native or Rust files in the same scenario, and rustc flags supplied by the recipe.

## Integration Points

It integrates with compiletest through neighboring `rmake.rs` files or Cargo manifests. Exported symbols, crate names, panic strategy, target triples, and attributes are part of the contract with the harness.

## Risks

Risks include changing symbol names, crate attributes, feature gates, panic/allocator assumptions, or type layouts in a way that makes the integration recipe test a different behavior than intended.

## Test and Build Signals

Signals are successful compilation of `atomic_lock_free.rs` under the recipe's flags, expected execution or failure mode, and matching stdout/stderr, object metadata, or linker behavior asserted by the surrounding test.
