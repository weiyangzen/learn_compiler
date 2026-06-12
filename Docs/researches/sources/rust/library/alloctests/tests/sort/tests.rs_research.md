# Research: sources/rust/library/alloctests/tests/sort/tests.rs

## Purpose

This file is the generic conformance and regression harness for Rust allocation-library slice sorting tests. It defines reusable property tests over the local `Sort` trait, then instantiates them for two concrete implementations backed by `slice::sort_unstable` and `slice::sort`. The suite stresses correctness, stability, deterministic behavior, comparison visibility, panic safety, preservation of elements under invalid comparators, and broad type coverage including boxed values, strings, cells, FFI-shaped values, large values, and trait-object fat pointers.

## Important APIs/data structures

- `TEST_LENGTHS` provides target-dependent input sizes, shortened for Miri and Emscripten and extended to 1,100,000 elements on ordinary non-Miri targets.
- `check_is_sorted<T, S>` is the central oracle wrapper. It clones the input, runs `S::sort`, verifies length preservation and sorted adjacent windows, and compares failures against `known_good_stable_sort::sort`.
- `test_is_sorted<T, S>` maps generated `i32` patterns into arbitrary sortable types.
- `DynTrait`, `DynValA`, and `DynValB` construct `Rc<dyn DynTrait>` values with custom `Ord` over dynamic dispatch, specifically to test fat-pointer and trait-object sorting.
- Conversion helpers such as `shift_i32_to_u32`, `extend_i32_to_u64`, `extend_i32_to_u128`, `string_from_i32`, and `cell_i32_from_i32` preserve ordering while changing representation.
- `CompCount` stores an element value plus a `Cell<u32>` comparison counter, allowing tests to observe whether every comparator read is reflected in the original slice.
- Macro families `gen_sort_test_fns*`, `define_instantiate_sort_tests!`, and `instantiate_sort_tests!` generate many per-pattern, per-type, per-sort test functions.

## Control flow

The file starts by defining helper types and test-generation macros, then declares individual `_impl` functions for properties. Pattern-based tests call into `patterns` to generate random, Zipf, uniform, sorted, ascending, descending, sawtooth, all-equal, pipe-organ, and other distributions. The generated public wrappers feed those implementations into `instantiate_sort_tests_gen!`. Finally, `mod unstable` and `mod stable` define local `SortImpl` adapters and instantiate the entire suite for each.

Correctness tests sort data and inspect adjacent pairs. Stability tests skip implementations whose name contains `unstable`, then verify that equal primary keys retain their secondary occurrence order. Panic tests first measure the number of comparisons, choose a deterministic random comparison index that will panic, catch unwinding, and assert that aggregate element identity is preserved. Invalid-`Ord` tests run several broken comparator strategies and accept either completion or panic, as long as the input multiset remains intact.

## Dependencies

This harness depends on `crate::sort::{Sort, known_good_stable_sort, patterns}` and `crate::sort::ffi_types::{F128, FFIOneKibiByte}`. It uses standard-library support from `Cell`, `Ordering`, `Debug`, `panic::catch_unwind`, `AssertUnwindSafe`, `Rc`, `env`, and `fs`. It relies on the custom test framework accepting macro-generated functions and on the `miri` and `target_os = "emscripten"` cfgs for runtime-size control.

## Integration points

The primary integration contract is the `Sort` trait: any additional sort implementation can be tested by invoking `instantiate_sort_tests!(SortImpl)`. The `patterns` module supplies deterministic seeded inputs, so failures can be reproduced across generated cases. Failure diagnostics integrate with the environment variable `WRITE_LARGE_FAILURE`; when set, large failing inputs and outputs are written to text files named with the random seed and sort implementation name.

## Risks

The suite intentionally contains very high-cardinality generated tests, which can be slow or memory-heavy outside the reduced Miri/Emscripten configurations. Stability detection is string-based through `S::name().contains("unstable")`, so a new unstable implementation with a misleading name would run incompatible stability assertions. The element-preservation checks mostly use sums for several properties, which can miss compensating corruptions even though the surrounding randomization reduces that risk. The panic-safety and invalid-comparator cases rely on unwinding support and are partly skipped under Miri or `panic = "abort"` style environments.

## Test/build signals

All generated functions are `#[test]` through `instantiate_sort_test_inner!`, with `#[cfg_attr(miri, ignore)]` applied to expensive cases marked `miri_no`. Successful execution means both stable and unstable Rust slice sorts satisfy the targeted allocation-test invariants for generated input distributions. No standalone build command is embedded in the file; it is meant to be compiled as part of the `alloctests` test crate.
