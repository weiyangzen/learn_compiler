# Research: sources/rust/src/tools/clippy/clippy_lints/src/matches/manual_map.rs

## Purpose
Detects manual `Option::map` implementations expressed as matches or if-let expressions returning `Some(transformed)` or `None`.

## Important APIs/Data Structures
The module exports `check_match` and `check_if_let`. Its key local helper is `get_some_expr`, which extracts the argument of a `Some(...)` constructor, including through empty blocks and user-provided unsafe blocks.

## Control Flow
The public check functions require two unguarded match arms or an if-let with else, then call the shared `manual_utils::check_with` with `get_some_expr`. If that shared parser returns suggestion data, this module emits `scrutinee.map(closure_or_function)` and wraps it in braces when needed for else-if contexts.

## Dependencies
Uses HIR arm/pattern/expression structures, Option `Some` lang-item resolution, unsafe block metadata, and Clippy diagnostics. Most safety checks are delegated to `manual_utils`.

## Integration Points
Part of the broader `matches` lint system under the parent `MANUAL_MAP` lint. It coordinates with `manual_utils`, which suppresses cases better handled by `OPTION_MAP_UNIT_FN` or `MATCH_AS_REF`.

## Risks
Only simple `Some(expr)` bodies are recognized. Complex transformations, guards, or patterns that cannot become closure arguments are intentionally ignored by `manual_utils`.

## Test/Build Signals
Tests should cover match and if-let forms, direct function suggestion, closure suggestion, unsafe blocks, references and `as_ref`, else-if bracing, unit-return suppression, and patterns unsupported by closure syntax.
