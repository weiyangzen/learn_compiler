# Research: sources/rust/src/tools/clippy/clippy_lints/src/transmute/transmutes_expressible_as_ptr_casts.rs

## Purpose
Flags transmutes that rustc's cast checker says can be expressed as ordinary pointer/address casts, producing a clearer `as` cast suggestion.

## Important APIs/Data Structures
The single API is `check(cx, e, from_ty, from_ty_adjusted, to_ty, arg, const_context) -> bool`. It uses `rustc_hir_typeck::cast::check_cast`, `CastKind`, and `clippy_utils::sugg::Sugg`.

## Control Flow
The function asks `check_cast` whether the transmute's source and destination types form a supported pointer cast. It rejects pointer-to-address casts in const context, adds an intermediate cast when ref-to-pointer adjustment was involved, and wraps suggestions in parentheses when parent precedence requires it.

## Dependencies
Depends on rustc cast classification, HIR parent lookup, expression precedence, and Clippy diagnostic suggestion helpers.

## Integration Points
This is a subcheck of the transmute lint family. It expects the caller to provide both original argument expression and type-adjustment metadata so suggestions preserve semantics.

## Risks
Incorrect precedence or adjustment handling could generate invalid code. Const-context filtering is important because some casts accepted outside const evaluation are not valid there.

## Test/Build Signals
Tests should include raw pointer casts, function pointer casts, address casts, adjusted references, parenthesized binary/member contexts, and const contexts where no lint should fire.
