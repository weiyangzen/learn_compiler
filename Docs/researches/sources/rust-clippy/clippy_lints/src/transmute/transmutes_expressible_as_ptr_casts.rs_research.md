# Research: sources/rust-clippy/clippy_lints/src/transmute/transmutes_expressible_as_ptr_casts.rs

## Purpose
Implements `TRANSMUTES_EXPRESSIBLE_AS_PTR_CASTS`, suggesting ordinary `as` casts when a transmute is only doing an allowed pointer/address/function-pointer cast.

## Important APIs/Data Structures
`check` receives the transmute expression, source/target types, original argument expression, adjustment state, and const-context flag.

## Control Flow
The function delegates cast classification to `rustc_hir_typeck::cast::check_cast`, maps accepted `CastKind` variants to a replacement expression via `Sugg`, adds parentheses when parent precedence requires them, and emits a suggestion.

## Dependencies
Depends on rustc cast classification, expression precedence, HIR parent lookup, `clippy_utils::sugg::Sugg`, and `span_lint_and_sugg`.

## Integration Points
Runs as one transmute-specific check and returns `true` only when it produced the pointer-cast diagnostic.

## Risks
Const contexts reject pointer-to-address casts that may not be const-valid. Ref-to-pointer adjustments need a two-step cast to avoid suggesting invalid direct address casts.

## Test/Build Signals
UI tests should cover raw pointer casts, array pointer casts, function pointer casts, const contexts, adjusted references, and parenthesized expressions. Build signal is compatibility with rustc `CastKind` variants.
