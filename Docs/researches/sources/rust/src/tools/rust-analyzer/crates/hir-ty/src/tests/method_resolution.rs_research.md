# Research: sources/rust/src/tools/rust-analyzer/crates/hir-ty/src/tests/method_resolution.rs

## Purpose
This file is the main hir-ty regression suite for method and associated-item resolution. It verifies inherent methods, trait methods, associated functions, generic receiver and return types, autoderef/autoref, unsizing, raw-pointer receivers, dyn trait dispatch, method priority, visibility, where clauses, const generics, local impls, deref chains, receiver adjustments, builtin deref behavior, private fallback, and several known edge cases.

## Important APIs/Data Structures
- `check_infer` validates detailed expression inference snapshots.
- `check_types` validates selected inferred types in inline annotations.
- `check_no_mismatches` checks that method resolution scenarios do not produce type mismatch diagnostics.
- `check` validates inline diagnostics where argument or receiver mismatches are expected.
- `expect!` stores expected inference snapshots.
- Fixtures define local traits, impls, associated methods, consts, `Deref`, `Receiver`, `IntoIterator`, `Box`, `ManuallyDrop`, dyn traits, type aliases, and const-generic data structures.

## Control Flow
Each test constructs a focused fixture and forces inference through the shared harness. Early tests check primitive, slice, array, struct, enum, module-qualified, and cross-crate associated method calls. The next group exercises trait method lookup over scoped traits, generic trait parameters, multiple impls, and priority rules. The middle and later groups cover autoderef/autoref ordering, where-clause filtering, overloaded methods and consts, supertrait methods, foreign opaque types, allocator and raw-pointer self types, dyn trait behavior, visibility, unnamed const impls, const-generic methods, array dispatch skipping, blanket impls, local impls, deref chains, receiver adjustments, minicore iterator resolution, private fallback, builtin `Box` deref, and `Receiver`-based receivers.

## Dependencies
- Depends on `expect_test` and sibling test helpers.
- Relies heavily on hir-ty method candidate collection, trait environment construction, autoderef, autoref, unsize coercion, visibility filtering, obligation solving, associated item lookup, const-generic substitution, and minicore lang-item modeling.
- Many fixtures use `//- minicore:` directives to provide `Deref`, `IntoIterator`, `Clone`, `Receiver`, `Box`, and related core traits.

## Integration Points
The file integrates name resolution, trait solving, inference, adjustment generation, diagnostics, and type display. Method lookup is a central editor feature for completion, go-to-definition, hover, and diagnostics, so these tests guard both semantic correctness and user-facing inferred types. Cross-crate fixtures and prelude/minicore cases ensure the method resolver sees items from crate dependencies and simulated core modules.

## Risks
- Method resolution is order-sensitive; changes to inherent-vs-trait, by-value-vs-autoref, or trait-before-autoderef priority can cascade through many tests.
- Where-clause and placeholder behavior can either admit invalid candidates or reject valid generic methods.
- Autoderef loops, recursive deref chains, and unsized receiver cases can create performance or termination issues.
- Visibility fallback tests depend on privacy handling and may regress when resolver recovery behavior changes.
- Const-generic and type-alias cases are vulnerable to substitution ordering bugs.

## Test/Build Signals
The file contains 88 `#[test]` cases. Passing it is a strong signal that hir-ty method resolution, receiver adjustment, and associated-item lookup work across primitive, generic, trait, dyn, deref, and const-generic scenarios.
