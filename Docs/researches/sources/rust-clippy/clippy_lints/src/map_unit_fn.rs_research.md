# Research: sources/rust-clippy/clippy_lints/src/map_unit_fn.rs

## Purpose
Implements `OPTION_MAP_UNIT_FN` and `RESULT_MAP_UNIT_FN`, warning when `.map(f)` is used only for side effects because `f` returns `()` or `!`.

## Important APIs/Data Structures
Helpers include `is_unit_type`, `is_unit_function`, `is_unit_expression`, `reduce_unit_expression`, `unit_closure`, `let_binding_name`, `suggestion_msg`, and `lint_map_unit_fn`. `MapUnit` is the late lint pass.

## Control Flow
`check_stmt` only handles semicolon statements outside expansion whose method chain includes `.map`. `lint_map_unit_fn` identifies whether the receiver is `Option` or `Result`, chooses `Some` or `Ok`, and then handles either a unit-returning function item or a one-argument closure returning unit/never. Suggestions rewrite the statement as `if let Some/Ok(binding) = receiver { ... }`, reducing simple closure bodies and preserving unsafe blocks where needed.

## Dependencies
Uses method-chain argument extraction, HIR closure and statement inspection, type checking, snippets with applicability, and diagnostic items for `Option`/`Result`.

## Integration Points
Standalone late lint over statements. It only fires for statement-position maps where discarding the mapped value is evident.

## Risks
Multi-statement closures fall back to placeholder suggestions. Binding names are heuristic, and complex map chains may not be recognized.

## Test/Build Signals
Tests should cover `Option` and `Result`, function pointers, closures with blocks/semicolons/unsafe, never-returning expressions, non-statement maps, and placeholder fallback.
