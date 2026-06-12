# Research: sources/rust/src/tools/rust-analyzer/crates/hir-ty/src/tests/patterns.rs

## Purpose
This file tests type inference and diagnostics for Rust patterns in hir-ty. It covers let patterns, references, tuples, arrays, slices, literals, ranges, match ergonomics, `if let`, for-loop patterns, or-patterns, ADT patterns, `Self` paths, generic patterns, constants, guards, closure parameter patterns, box and deref patterns, ellipsis patterns, cfg-filtered parameters, C varargs, alias-qualified patterns, const references, and destructuring assignment.

## Important APIs/Data Structures
- `check_infer` validates full inference snapshots for pattern-heavy fixtures.
- `check_infer_with_mismatches` validates snapshots plus expected diagnostics.
- `check_types` validates selected inline inferred types.
- `check_no_mismatches` validates accepted pattern scenarios.
- `check` validates inline mismatch diagnostics, such as reference mutability errors.
- Fixtures use `expect!`, local ADTs, consts, type aliases, trait associated types, minicore iterator/deref support, `VaListImpl`, and `deref!` pattern support.

## Control Flow
Tests construct focused fixtures and run the corresponding helper. Early tests infer basic bindings and literal/range patterns. The middle of the file checks match ergonomics, slice/array lengths, string and byte-string patterns, or-pattern type consistency, ADT and enum variant resolution, const patterns, guards, closure parameters, and specialized syntax such as tail, box, tuple ellipsis, const block, and macro-generated patterns. The final tests cover cfg-controlled parameters, varargs lowering, reference pattern mutability diagnostics, type alias and qualified path lookup in patterns, const reference matching, destructuring assignment, and nested deref patterns.

## Dependencies
- Depends on `expect_test` and sibling test helpers.
- Relies on pattern lowering, binding mode inference, match ergonomics, constructor/path resolution in value namespace, const evaluation enough for patterns, array/slice length handling, closure signature inference, loop desugaring through `IntoIterator`, and diagnostic reporting.
- Uses minicore features for iterator, add, builtin impls, box, and deref pattern behavior.

## Integration Points
Pattern typing ties together expression inference, name resolution, const resolution, match ergonomics, diagnostics, and control-flow constructs. These tests protect editor features that infer binding types in `let`, `match`, closure parameters, `for` loops, and destructuring assignments. The alias and qualified-path tests also connect pattern lookup to the same type/value namespaces used elsewhere in hir-ty.

## Risks
- Binding modes are sensitive to reference depth and mutability; small changes can flip inferred `T`, `&T`, and `&mut T`.
- Slice and array pattern logic can mis-handle lengths, tails, and rest patterns.
- Or-patterns must keep alternatives type-compatible without producing duplicate or misplaced diagnostics.
- Const and path patterns are vulnerable to namespace confusion, especially with aliases and associated types.
- Deref patterns depend on lang-item/minicore support and must avoid uncontrolled autoderef recursion.

## Test/Build Signals
The file contains 38 `#[test]` cases. Passing it signals that hir-ty can infer bindings and report diagnostics across the major Rust pattern forms used in expressions, parameters, loops, matches, and assignments.
