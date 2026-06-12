# Research: sources/rust-clippy/clippy_lints/src/unit_return_expecting_ord.rs

## Purpose
Defines `UNIT_RETURN_EXPECTING_ORD`, detecting closures passed to APIs expecting an `Ord` or `PartialOrd` key when the closure actually returns `()`.

## Important APIs/Data Structures
Key helpers are `get_trait_predicates_for_trait_ids`, `get_projection_pred`, `get_args_to_check`, and `check_arg`.

## Control Flow
`check_expr` looks at method calls with closure/path arguments, resolves `FnMut`, `Ord`, and `PartialOrd` predicates for the called method, identifies closure argument positions whose output participates in ordering bounds, and checks whether those closures return unit, optionally pointing to a trailing semicolon.

## Dependencies
Uses rustc generic predicates, projection predicates, method type-dependent def IDs, closure type data, HIR bodies, spans, and diagnostics.

## Integration Points
Registered as a late lint pass for method-call expressions, complementing unit comparison diagnostics.

## Risks
Complex generic bounds and projection predicates are hard to interpret; missed or overbroad argument matching affects lint accuracy. Intentional unit ordering remains hard to express cleanly.

## Test/Build Signals
Test `sort_by_key`-style APIs, `Ord` and `PartialOrd` bounds, closure bodies with and without trailing semicolons, non-closure args, custom methods, and methods without relevant predicates.
