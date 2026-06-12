# Research: sources/rust/src/tools/clippy/clippy_lints/src/matches/manual_filter.rs

## Purpose
Detects manual `Option::filter` implementations in matches, if-let expressions, and `and_then` closures.

## Important APIs/Data Structures
This module exports `check_match`, `check_if_let`, and `check_and_then_method`. `get_cond_expr` extracts the predicate from `if cond { Some(x) } else { None }`, returning `SomeExpr` with unsafe and negation flags. `add_ampersand_if_copy` adjusts closure patterns for `Copy` options.

## Control Flow
For match and if-let forms, the module delegates structural parsing to `manual_utils::check_with`, passing `get_cond_expr` as the extractor. The resulting suggestion becomes `scrutinee.filter(|...| predicate)`. For `and_then`, it specifically recognizes `opt.and_then(|x| if predicate { Some(x) } else { None })` and replaces the method name and closure body with `filter(...)`.

## Dependencies
Uses `as_some_expr`, Option `None` recognition, unsafe-block detection, copy trait checks, source snippets, and shared option-pattern logic from `manual_utils`.

## Integration Points
Part of the `matches` lint family and uses the parent `MANUAL_FILTER` lint. It shares safety and borrowing logic with `manual_map` through `manual_utils::check_with`.

## Risks
The condition extraction requires exactly one `Some(binding)` and one `None`, with simple block peeling. Unsafe blocks are preserved in suggestions, and negated predicates are generated when the `then` branch returns `None`.

## Test/Build Signals
Tests should include match, if-let, `and_then`, predicate negation, unsafe blocks, Copy and non-Copy options, references requiring `as_ref`/`as_mut`, unit-return conflict with map-unit lint, and non-simple Some/None bodies.
