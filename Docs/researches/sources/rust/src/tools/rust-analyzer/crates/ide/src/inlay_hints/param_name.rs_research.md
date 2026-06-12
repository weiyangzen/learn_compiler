# Research: sources/rust/src/tools/rust-analyzer/crates/ide/src/inlay_hints/param_name.rs

## Purpose

This file implements parameter name inlay hints for function, method, and closure calls. It also optionally shows the next expected parameter name for incomplete calls.

## Important APIs/Data Structures

- `hints` is the entry point for call-like `ast::Expr` nodes.
- `get_callable` resolves call expressions and method call expressions to `hir::Callable` plus an `ast::ArgList`.
- `should_hide_param_name_hint` and `should_hide_missing_param_hint` implement noise-reduction heuristics.
- `get_segment_representation` normalizes argument expressions into path/name segments for similarity checks.
- `missing_arg_hint_position` places missing-argument hints at the closing parenthesis.

## Control Flow

The function exits unless parameter hints are enabled or the expression cannot resolve to a callable. It zips callable parameters with argument-list slots, skips missing arguments for the regular pass, maps argument ranges to the original file, and obtains parameter names. Hints are suppressed for empty names, `ra_fixture` parameters, obvious unary-function parameters, suffix matches against the function name, and argument expressions that already resemble the parameter.

For remaining arguments, it emits before-position `InlayKind::Parameter` hints with optional linked locations to the parameter definition. If `parameter_hints_for_missing_arguments` is enabled, it counts provided arguments and, when fewer than total parameters, emits one hint for the next missing parameter at the closing parenthesis unless simplified heuristics suppress it.

## Dependencies

The module depends on `hir::{EditionedFileId, Semantics}`, `RootDatabase`, `FamousDefs`, `either::Either`, `stdx::to_lower_snake_case`, syntax AST traits, and crate-local inlay types.

## Integration Points

This is the main parameter-hint provider in the inlay traversal. Generic parameter hints reuse `is_argument_similar_to_param_name`. Labels honor `render_colons` and link back to parameter source locations through lazy location resolution.

## Risks

Heuristics trade off noise and completeness, so some useful hints may be hidden when names resemble arguments or constructors. Original-file filtering avoids macro-expanded hint leakage but can suppress hints in generated contexts. Missing-argument hints are intentionally limited to the next parameter, not all missing parameters.

## Test/Build Signals

Tests cover basic function calls, closures, unary suppression, similar-name behavior, method/self parameters, literals, empty argument slots, rich function call examples, constructor and field-expression heuristics, and missing-argument hints for empty, partial, method, complete, and heuristic-suppressed calls.
