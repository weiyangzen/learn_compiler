# Research: sources/rust-clippy/clippy_lints/src/matches/manual_map.rs

## Purpose
Provides helper logic for `MANUAL_MAP`, detecting manual `Option::map` implementations in matches and if-let expressions.

## Important APIs/Data Structures
Exports `check_match` and `check_if_let`, both of which call local `check`. `get_some_expr` extracts the expression inside `Some(...)`, tracking whether it was inside a user-provided unsafe block through `SomeExpr`.

## Control Flow
`check_match` requires exactly two unguarded arms and forwards them to `check`. `check_if_let` forwards let pattern, scrutinee, then body, and else body. `check` delegates most Option pattern validation and closure body construction to `manual_utils::check_with`; if successful it emits `.map(body)` on the scrutinee, wrapping in braces when the shared utility says the expression context needs it. `get_some_expr` recursively peels empty blocks and records unsafe blocks until it finds a direct `Some(arg)` constructor.

## Dependencies
Uses parent lint `MANUAL_MAP`, shared `manual_utils::{check_with, SomeExpr}`, HIR match/if/block data, Option constructor recognition, and diagnostic suggestion helpers.

## Integration Points
Not a standalone pass; used by the matches lint module when it has already identified candidate match/if-let syntax.

## Risks
Only direct `Some(expr)` bodies, optionally through empty blocks, are supported. More complex expressions are ignored to keep suggestions reliable.

## Test/Build Signals
Tests should cover match and if-let paths, unsafe blocks, needed braces, else-body handling, guarded-arm suppression, non-Option constructors, and complex bodies that should not lint.
