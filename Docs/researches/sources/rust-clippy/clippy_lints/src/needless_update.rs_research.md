# Research: sources/rust-clippy/clippy_lints/src/needless_update.rs

## Purpose
Warns when a struct update expression includes `..base` even though every field of the struct is already specified.

## Important APIs/Data Structures
Defines `NEEDLESS_UPDATE`. The only pass state is `NeedlessUpdate`; it inspects `ExprKind::Struct` with `StructTailExpr::Base`.

## Control Flow
`check_expr` matches struct literals with a base update. It retrieves the expression type, requires an ADT, compares the number of explicit fields with the number of fields in the non-enum variant, and skips non-exhaustive field lists. The diagnostic is placed on the base expression span.

## Dependencies
Uses HIR struct expressions, rustc middle `ty::Adt`, and Clippy's basic span-lint diagnostic helper.

## Integration Points
Runs as a simple late lint after type checking so field counts and non-exhaustive metadata are available.

## Risks
It reports only when all fields are syntactically specified. Non-exhaustive structs are skipped because update syntax may carry forward hidden fields or preserve forward compatibility.

## Test/Build Signals
Tests should cover normal structs, tuple-like limitations if applicable, non-exhaustive structs, partial updates, macro-generated literals, and field count behavior across visibility.
