# Research: sources/rust/src/tools/clippy/clippy_lints/src/transmute/missing_transmute_annotations.rs

## Purpose
Implements `MISSING_TRANSMUTE_ANNOTATIONS`, warning when `transmute` is called without explicit source and destination generic arguments.

## Important APIs/Data Structures
Helpers inspect parent local bindings (`get_parent_local_binding_ty`), detect function tail blocks (`is_function_block`), detect unnameable opaque/inherent alias types, and build context-sensitive help for naming source/destination types.

## Control Flow
`check` skips external macro spans and calls with fully specified non-infer generics. It suppresses cases where a local binding has an explicit non-infer type or where the transmute is the whole function block tail expression. Otherwise it lints the `transmute` path suffix and either suggests `transmute::<from, to>` or explains that unnameable types need names/annotations.

## Dependencies
Uses rustc HIR parent iteration, generic argument syntax, type kinds, source text helpers, and the parent module's lint declaration.

## Integration Points
Called from `transmute/mod.rs` with already inferred `from_ty` and `to_ty`. It complements other transmute safety lints by making programmer intent explicit.

## Risks
Suppression for annotated locals and function tails assumes the surrounding type context is enough documentation. Some inferred types cannot be named directly, so no machine fix is possible.

## Test/Build Signals
Tests should cover no generics, partial/infer generics, full generics, annotated lets, `let _: _`, function tail expressions, block-wrapped lets, opaque/inherent aliases, and macro-origin paths.
