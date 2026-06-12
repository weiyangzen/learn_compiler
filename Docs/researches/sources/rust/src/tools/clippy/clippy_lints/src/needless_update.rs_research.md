# Research: sources/rust/src/tools/clippy/clippy_lints/src/needless_update.rs

## Purpose
Warns when a struct update expression includes `..base` even though every field of the struct is already explicitly specified.

## Important APIs/data structures
The late lint `NEEDLESS_UPDATE` examines HIR `ExprKind::Struct` with `StructTailExpr::Base`. It uses the ADT definition to compare supplied field count with the variant field count.

## Control flow
`check_expr` matches struct literals with a base update, obtains the expression type, verifies it is an ADT, checks that all fields are present, and skips non-exhaustive field lists. It reports on the base expression span.

## Dependencies
Uses rustc HIR struct expression data, typeck expression types, and `ty::Adt` metadata.

## Integration points
Runs as a simple late expression lint and depends on type checking to resolve the struct variant and field count.

## Risks
It only considers the non-enum variant field list and deliberately suppresses non-exhaustive structs. It does not provide a rustfix because removing the base can alter formatting and comments.

## Test/build signals
Tests should cover complete and incomplete updates, tuple and regular structs if applicable, non-exhaustive structs, macro spans, and generic struct types.
