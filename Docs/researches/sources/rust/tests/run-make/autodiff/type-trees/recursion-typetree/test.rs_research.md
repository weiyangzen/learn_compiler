# Research: sources/rust/tests/run-make/autodiff/type-trees/recursion-typetree/test.rs

## Purpose

`sources/rust/tests/run-make/autodiff/type-trees/recursion-typetree/test.rs` is a Rust input crate or module for the `recursion-typetree` compiler integration scenario. It provides the codegen, linker, ABI, Cargo, sanitizer, autodiff, or target-specific behavior exercised by the adjacent recipe. The file focuses on the experimental autodiff pipeline and type-tree analysis.

## Important APIs and Data Structures

- Rust items include function `test_node`, function `test_graph`, function `test_deep`, function `main`, struct `to`, struct `Node`, struct `GraphNodeA`, struct `GraphNodeB`, struct `Level1`, struct `Level2`.
- Attributes include `derive(Clone)`, `no_mangle`.
- Imports include `std::autodiff::autodiff_reverse`.
- Macro calls include `vec!`.

## Control Flow

`main` is the runtime entry point for this test input. The run-make recipe or Cargo scenario compiles it with specific flags, links it with adjacent artifacts when needed, and then executes or inspects the result.

## Dependencies

Dependencies are `autodiff`, the Rust standard/core/alloc crates visible from the target, adjacent native or Rust files in the same scenario, and rustc flags supplied by the recipe.

## Integration Points

It integrates with compiletest through neighboring `rmake.rs` files or Cargo manifests. Exported symbols, crate names, panic strategy, target triples, and attributes are part of the contract with the harness.

## Risks

Risks include changing symbol names, crate attributes, feature gates, panic/allocator assumptions, or type layouts in a way that makes the integration recipe test a different behavior than intended.

## Test and Build Signals

Signals are successful compilation of `test.rs` under the recipe's flags, expected execution or failure mode, and matching stdout/stderr, object metadata, or linker behavior asserted by the surrounding test.
