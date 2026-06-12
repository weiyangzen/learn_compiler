# Research: sources/rust/src/tools/rust-analyzer/crates/hir-ty/src/mir/lower/pattern_matching.rs

## Purpose

This file lowers Rust patterns into MIR control flow and binding assignments. It supports matching in `let`, `if let`, `match`, function parameters, self parameters, and destructuring assignments. Its key design is a two-phase algorithm: first check whether a pattern matches, then bind or assign only on the confirmed path.

## Important APIs/Data Structures

- `pattern_match` performs `Check` then `Bind`, returning the matched block and optional mismatch block.
- `pattern_match_assignment` runs pattern lowering in `Assign` mode for destructuring assignment.
- `match_self_param` binds explicit self parameters.
- `MatchingMode` has `Check`, `Bind`, and `Assign` modes.
- `AdtPatternShape` describes tuple, record, or unit ADT pattern layout.
- Helper methods include `pattern_match_inner`, `pattern_match_binding`, `push_match_assignment`, `pattern_match_const`, `pattern_matching_variant`, `pattern_matching_variant_fields`, `pattern_match_adt`, and `pattern_match_tuple_like`.

## Control Flow

`pattern_match_inner` applies pattern adjustments as deref projections and then dispatches by HIR pattern kind. Wildcards pass through. Tuple, tuple-struct, record, slice, ref, and ADT patterns project into subplaces and recurse. Or-patterns build a shared success block and chain each alternative's mismatch path into the next alternative. Range, literal, const-path, and enum-variant patterns emit comparisons or discriminant switches with success and mismatch blocks.

In `Check` mode, the code emits runtime tests: enum discriminants, equality against literal/const operands, range comparisons, and dynamic slice length checks. In `Bind` mode, it emits storage-live and binding assignments for pattern bindings. In `Assign` mode, it writes into existing local or expression places instead of creating new bindings.

Bindings respect inferred binding modes. By-value bindings copy from the condition place; `ref` bindings emit shared borrows; `ref mut` bindings emit mutable borrows. Tuple-like ellipsis and slice prefix/suffix handling project fields or constant indices from either end.

## Dependencies

- Uses `MirLowerCtx` for blocks, temporaries, assignments, constants, discriminants, projection interning, storage live, and resolver updates.
- Depends on HIR pattern forms, `VariantFields`, names, and expression ids from `hir_def`.
- Relies on inference for pattern types, pattern adjustments, binding modes, variant resolution, associated const resolution, and path hygiene.
- Uses MIR rvalues, operands, `SwitchTargets`, `BinOp`, and `TerminatorKind`.
- Uses next-solver `GenericArgs` for const patterns with generic substitutions.

## Integration Points

- Main lowering calls `pattern_match` for `let`, `if let`, `match` arms, function parameters, and initialized `let` statements.
- Assignment lowering calls `pattern_match_assignment` for destructuring assignment.
- `lower_params_and_bindings` uses this module to destructure function parameters and `self`.
- Enum discriminant matching integrates with const-eval through `const_eval_discriminant`.
- Const-path patterns integrate with resolver and associated-const resolution.

## Risks

- The two-phase design avoids premature moves, but any new binding-producing pattern must preserve the separation between checking and binding.
- Dynamic slice patterns emit runtime length checks only for slice types; invalid inferred types become `TypeError`.
- Several pattern forms are unsupported: box patterns, deref patterns, const-block patterns, and non-literal expression-path literals.
- Union pattern matching is rejected as a type error.
- Or-pattern lowering creates shared success and mismatch blocks; mistakes there can leave unterminated blocks or bind the wrong alternative.
- Const and range patterns rely on literal/const operand lowering, so associated constants and unsupported const forms can fail with `NotSupported`.

## Test/Build Signals

- MIR lowering tests and interpreter tests exercise `if let`, matches, destructuring, ranges, slices, enum variants, and drop behavior around failed matches.
- Borrow checking is a key signal because binding modes and storage-live placement affect borrow validity.
- Pretty-printed MIR should show discriminant switches, equality comparisons, length checks, and storage-live/binding assignments in expected blocks.
