# Research: sources/rust-clippy/clippy_lints/src/tuple_array_conversions.rs

## Purpose
Defines the `TUPLE_ARRAY_CONVERSIONS` pass, which detects hand-written tuple-to-array and array-to-tuple conversions that can use `.into()` or `From`.

## Important APIs/Data Structures
`TupleArrayConversions` stores MSRV state. Core helpers are `check_array`, `check_tuple`, `all_bindings_are_for_conv`, and `ToType`.

## Control Flow
`check_expr` filters external macros and MSRV, then inspects array and tuple literals of length 1 through 12. The helpers verify field/index/path patterns, ensure bindings originate from the expected tuple or slice pattern, check single-use and type equality, then emit help.

## Dependencies
Uses HIR expression and pattern APIs, typeck results, MSRV utilities, `local_used_once`, `get_enclosing_block`, `Itertools::all_equal`, and diagnostics.

## Integration Points
Registered as a `LateLintPass`; integrates with rustc expression visiting and Clippy configuration.

## Risks
Suggestions are help-only because conversions can hide asymmetry and lifetime or mutability subtleties. The lint deliberately limits tuple/array arity to std conversion support.

## Test/Build Signals
Test hand-written conversions in `map`, tuple field access, array indexing, destructured bindings, reused locals, mismatched types, macros, and MSRV below/above support.
