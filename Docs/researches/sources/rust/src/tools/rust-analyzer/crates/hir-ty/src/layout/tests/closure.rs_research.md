# Research: sources/rust/src/tools/rust-analyzer/crates/hir-ty/src/layout/tests/closure.rs

## Purpose
This file extends layout tests to closure expression types and closure capture behavior. It checks that rust-analyzer computes the same closure layout as the host compiler across zero-capture, move capture, reference capture, mutation, nested closures, field-specific captures, and pattern-driven captures.

## Important APIs/data structures
- The file imports the exported `size_and_align_expr!` macro from the parent test module.
- Each `#[test]` provides Rust snippets whose runtime value's size/alignment are compared with rust-analyzer's inferred expression layout.
- Minicore options such as `copy`, `deref_mut`, and `fn` provide enough core traits/operators for capture and closure typing scenarios.

## Control flow
Tests expand through `size_and_align_expr!`, which evaluates the snippet natively to get `size_of_val` and `align_of_val`, then builds a fixture expression for `eval_expr`. The parent machinery infers the `goal` binding type and calls `layout_of_ty`, which for `TyKind::Closure` delegates to the closure's tupled upvars type.

## Dependencies
The tests depend on parent `layout/tests.rs` infrastructure, closure inference/capture analysis, upvar tuple typing, minicore fixtures, and the layout handling of tuple, reference, and ADT field types.

## Integration points
This file directly validates integration between closure analysis and layout: captured places must become the right tupled upvar types for `layout_of_ty` to match rustc. The field-specific tests connect pattern/use analysis and capture precision to binary layout. The nested closure tests stress inference of closure values containing other closures.

## Risks
Several tests are commented out with FIXME notes for behavior introduced by rust-lang/rust#138961 and tracked in rust-analyzer#21274, so capture behavior is known to be incomplete for some pattern cases. Because comparisons use the host compiler, changes in rustc closure layout or capture precision can affect expectations.

## Test/build signals
Passing these tests is a strong signal that closure capture typing and layout delegation agree with the host compiler for the covered capture modes. Failures can indicate issues in closure analysis, inferred upvar tuple construction, or generic layout code rather than this test file itself.
