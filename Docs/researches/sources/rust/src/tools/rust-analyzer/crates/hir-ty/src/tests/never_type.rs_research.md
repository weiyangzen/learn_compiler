# Research: sources/rust/src/tools/rust-analyzer/crates/hir-ty/src/tests/never_type.rs

## Purpose
This file tests hir-ty handling of the never type `!` and diverging expressions. It documents how `return`, `loop {}`, empty matches, diverging match arms, let-else, impossible places, assignments, binary operators, destructuring assignment, and struct update syntax interact with coercion, reinference, and diagnostics.

## Important APIs/Data Structures
- `check_types` validates selected inferred types.
- `check_infer_with_mismatches` validates detailed inference snapshots and expected mismatch diagnostics.
- `check_no_mismatches` asserts no type mismatch diagnostics for accepted divergence/coercion cases.
- `expect!` stores detailed snapshots for complex diverging-expression cases.
- Fixtures use `Option`, generic `gen<T>() -> T`, `From`, match expressions, let-else, raw pointers, field projection, reference bindings, `Box`-like or pointer-producing helpers, and struct update syntax.

## Control Flow
Tests start with simple inference of `return` and generic values constrained by diverging branches. They then verify reinference where an initial `!`-like unknown is later constrained to `()`, `i32`, or `&str`. Branching tests check `if` and `match` coercion when some or all arms diverge. Larger snapshot tests exercise diagnostics for diverging expressions, let-else requirements, reservation impls, diverging place matching, assignment to never-typed places, binary operator divergence, destructuring assignment, and never coercion inside struct update.

## Dependencies
- Depends on `expect_test` and sibling helpers from the test module.
- Relies on inference variables, branch coercion, fallback/reinference behavior, match exhaustiveness information for empty matches, place-vs-value classification, adjustment/coercion code, and diagnostic emission.
- Some cases require minicore features such as `from`; most fixtures are self-contained.

## Integration Points
Never-type behavior is cross-cutting: it affects expression inference, control-flow typing, coercions, diagnostics, pattern matching, and method/trait solving recovery. This file acts as a regression surface for places where divergence should guide type inference without creating false mismatches or treating every never-typed place as an actually diverging expression.

## Risks
- `!` can coerce to many expected types, so overly eager fallback can hide true errors while delayed fallback can leave user-visible `{unknown}` types.
- Place expressions of type `!` are subtle: reading a diverging place differs from assigning to, matching on, or projecting from it.
- Let-else and empty-match behavior can regress if control-flow typing changes independently of inference.
- The detailed snapshots are sensitive to ordering and wording of inferred types and mismatch spans.

## Test/Build Signals
The file contains 37 `#[test]` cases. Passing it signals that hir-ty treats divergence and never coercions consistently across expressions, branches, patterns, assignments, and diagnostics.
