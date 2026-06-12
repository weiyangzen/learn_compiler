# Research: sources/rust-clippy/clippy_lints/src/useless_conversion.rs

## Purpose
Implements `USELESS_CONVERSION`, detecting redundant `Into`, `TryInto`, `From`, `TryFrom`, `IntoIterator`, and conversion-function uses where source and target types are effectively the same.

## Important APIs/Data Structures
`UselessConversion` tracks try-desugar arms and expansion depth. Key helpers are `into_iter_bound`, `into_iter_call`, `into_iter_deep_call`, `has_eligible_receiver`, `adjustments`, and `MethodOrFunction::param_pos`.

## Control Flow
`check_expr` skips expansions, suppresses try-desugar arms, handles conversion functions in map-like calls, `.into()`, `.into_iter()` in generic `IntoIterator` arguments and same-type iterator contexts, `.try_into()`, `TryFrom::try_from`, and `From::from`. `check_expr_post` pops try/expansion state.

## Dependencies
Depends on extensive `clippy_utils` type/resolution/snippet helpers, rustc HIR, typeck adjustments, trait predicate evaluation, inference contexts, diagnostic names, lang items, and type comparison modulo regions.

## Integration Points
Runs as a broad late expression lint and integrates with trait selection to prove that removing `.into_iter()` still satisfies other generic bounds. It also coordinates with rustc desugarings and macro expansion depth to avoid bad suggestions.

## Risks
This file is high-risk because it makes type-directed removal suggestions. Edge cases include Copy iterators, mutable bindings, FnMut iterator methods, range edition migration, type aliases, generic predicates, and nested `.into_iter()` chains.

## Test/Build Signals
Tests should cover all conversion families, map/map_err/control-flow adapters, generic `IntoIterator` parameters with extra bounds, nested iterators, mutable locals, Copy values, ranges, try desugaring, and type aliases. Build signals include trait-selection and typeck API compatibility.
