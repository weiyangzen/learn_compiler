# Research: sources/rust-clippy/clippy_lints/src/unit_types/let_unit_value.rs

## Purpose
Implements `LET_UNIT_VALUE`, warning on useless bindings whose pattern type is unit.

## Important APIs/Data Structures
`check` is the entry point; `UnitVariableCollector` gathers uses for suggestions; inference helpers include `expr_needs_inferred_result`, `each_value_source_needs_inference`, and `needs_inferred_result_ty`.

## Control Flow
The check skips explicit unit destructuring, macro/async cases, literal unit initializers, and annotated `_: ()`. It either suggests wildcard binding when inference requires preserving the binding or removes the `let` and rewrites variable uses to `()`, with special handling for format captures and field shorthand.

## Dependencies
Uses HIR visitors, format-argument storage, source span rewriting, value-source analysis, local assignment traversal, typeck results, and diagnostic suggestions.

## Integration Points
Called from `unit_types/mod.rs` in the `check_local` hook.

## Risks
Automated rewrites are span-sensitive and must preserve type inference. Format captures cannot be naively replaced without changing macro syntax.

## Test/Build Signals
Test unit locals, wildcard and `let ()`, annotated unit, inference-dependent calls, reused variables, field shorthand, format captures, async/await desugaring, macros, and suggestion applicability.
