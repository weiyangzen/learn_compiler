# Research: sources/rust-clippy/clippy_lints/src/let_with_type_underscore.rs

## Purpose
`let_with_type_underscore.rs` implements `LET_WITH_TYPE_UNDERSCORE`. It removes redundant explicit `_` type annotations from local variable declarations.

## Important APIs/data structures
The stateless early pass is `UnderscoreTyped`. It inspects AST `Local` nodes and type kind `TyKind::Infer`. Span utilities locate the preceding colon and leading whitespace for removal.

## Control flow
`check_local` requires a local with an explicit type, that type must be `_`, the local and type spans must share syntax context, and the code must not come from external or proc macros. It extends the type span back to the colon, includes leading whitespace, and emits a machine-applicable empty replacement.

## Dependencies
The lint depends on rustc AST local/type nodes, early lint APIs, source map span extension, proc-macro detection, and diagnostic suggestions.

## Integration points
`lib.rs` registers `UnderscoreTyped` in the early pass array. It is intentionally syntactic and runs before type inference, because it only cares about the explicit annotation text.

## Risks
Removal precision relies on finding the preceding colon in source text. The lint skips differing syntax contexts to avoid macro hygiene issues.

## Test/build signals
Tests should cover simple locals, whitespace and comments around `: _`, macro exclusions, non-infer explicit types, and pattern declarations. Build risks include AST local/type span APIs.
