# Research: sources/rust/src/tools/rust-analyzer/crates/hir-ty/src/tests/diagnostics.rs

## Purpose
This file is a focused regression suite for hir-ty type mismatch diagnostics. It checks that expression inference reports mismatches at useful spans for return expressions, explicit `return`, `if` branches, block tail expressions, match arms, method-call syntax, and field-call ambiguity. It also documents cases where diagnostics must be suppressed because unresolved projections or associated type position `impl Trait` would otherwise create false positives.

## Important APIs/Data Structures
- `check` validates inline type and diagnostic annotations embedded in fixture comments.
- `check_no_mismatches` asserts that a fixture emits no type mismatch diagnostics.
- The fixtures use function bodies, conditionals, match expressions, local structs, function-pointer fields, associated functions, trait associated types, and `type Assoc = impl Sized`.
- Diagnostic expectations are encoded as comments like `expected &'static str, got i32`, and inferred types are checked with `type: ...` markers.

## Control Flow
Each `#[test]` builds a small Rust fixture and immediately delegates to the shared test helper. The first five tests vary how an `i32` reaches a function declared to return `&'static str`, covering tail expressions, `return`, and `if` branches. `non_unit_block_expr_stmt_no_semi` checks non-unit expression statements and match arm unification. The no-mismatch tests exercise tolerance around AT-PIT and unresolved projection state. The final tests distinguish calling a callable field from accidentally using associated-function syntax as a method call.

## Dependencies
- Depends only on sibling helpers imported from `super::{check, check_no_mismatches}`.
- Relies on hir-ty expression inference, expected-type propagation, branch coercion, method/field lookup, projection handling, and diagnostic rendering.
- The fixtures are self-contained except for fixture directives such as `//- minicore: option, sized`.

## Integration Points
This module connects the inference engine to the diagnostic test harness. It verifies that hir-ty can turn internal expected/actual type pairs into source-attached diagnostics while leaving ambiguous or unresolved code quiet. Method-call cases also overlap with method resolution behavior, because the diagnostic location and result type depend on whether the syntax is treated as a field call, associated function, or missing method.

## Risks
- Inline ranges are brittle: display or parser changes can move labels without changing semantics.
- Suppression around unresolved projections is valuable but dangerous if it masks real mismatches.
- Field-call and associated-call syntax has phase-ordering risk; changes in name resolution or method resolution may alter whether the error is shown as a mismatch, an unknown method, or an inferred unknown type.

## Test/Build Signals
The file contains 10 `#[test]` cases. Passing this module signals that core mismatch diagnostics still work and that known false-positive cases around AT-PIT and unresolved projections remain suppressed.
