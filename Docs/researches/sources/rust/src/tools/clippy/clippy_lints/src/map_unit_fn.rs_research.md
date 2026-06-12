# Research: sources/rust/src/tools/clippy/clippy_lints/src/map_unit_fn.rs

## Purpose
Detects statement-level `Option::map` or `Result::map` calls where the mapped function or closure returns `()` or `!`, and suggests `if let`.

## Important APIs/Data Structures
This file declares `OPTION_MAP_UNIT_FN` and `RESULT_MAP_UNIT_FN`, implemented by `MapUnit`. Helpers include `is_unit_type`, `is_unit_function`, `is_unit_expression`, `reduce_unit_expression`, `unit_closure`, `let_binding_name`, `suggestion_msg`, and `lint_map_unit_fn`.

## Control Flow
`check_stmt` only handles semicolon statements, avoiding expressions whose mapped return value is used. It recognizes a `.map(...)` method chain. The receiver type selects `Option`/`Some` or `Result`/`Ok`. Function arguments are checked by function signature output; closure arguments are checked by closure body type. Suggestions convert to `if let Variant(binding) = receiver { body }`, reducing simple unit blocks and preserving unsafe blocks when needed.

## Dependencies
Uses method-chain helpers, HIR closure/body inspection, function signatures, snippet utilities, rustc type kinds, and Clippy diagnostics.

## Integration Points
The lint integrates with both Option and Result APIs and with `manual_utils` indirectly because that module suppresses `manual_map` when this lint should own unit-returning cases.

## Risks
Suggestion quality depends on reducing closure bodies safely; multi-statement closures fall back to placeholders. Only statement-position `.map` calls are linted, because expression-position semantics differ.

## Test/Build Signals
Tests should cover function pointers, closures with expression and block bodies, unsafe blocks, never-returning functions, Option and Result receivers, non-unit map calls, used map results, and method-chain detection.
