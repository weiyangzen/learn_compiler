# Research: sources/rust/src/tools/clippy/clippy_lints/src/tuple_array_conversions.rs

## Purpose
Detects manual tuple-to-array and array-to-tuple conversions that could be written with `.into()` for arities supported by the standard library.

## Important APIs/Data Structures
Defines `TUPLE_ARRAY_CONVERSIONS`, `TupleArrayConversions { msrv }`, `check_array`, `check_tuple`, `all_bindings_are_for_conv`, and `ToType`.

## Control Flow
`check_expr` filters external macros and MSRV, then inspects array or tuple literals of length 1 through 12. The array path recognizes tuple fields or bindings; the tuple path recognizes array indexing or bindings. Shared validation checks parent patterns, single-use locals, equal element types, and conversion shape.

## Dependencies
Uses Clippy MSRV support, HIR typeck, local-use visitors, itertools `all_equal`, literal matching, and proc-macro filtering.

## Integration Points
Registered as a `LateLintPass`. It integrates with Clippy configuration through `Conf::msrv`.

## Risks
Suggestions are help-only because `.into()` can hide asymmetries or require type annotations. Binding-use analysis is conservative to avoid changing later local uses.

## Test/Build Signals
Tests should cover tuple field extraction, array indexing, let-binding conversions, mixed element types, repeated local uses, proc macro spans, and MSRV below the conversion feature.
