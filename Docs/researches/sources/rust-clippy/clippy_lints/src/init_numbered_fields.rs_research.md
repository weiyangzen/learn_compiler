# Research: sources/rust-clippy/clippy_lints/src/init_numbered_fields.rs

## Purpose
`init_numbered_fields.rs` implements `INIT_NUMBERED_FIELDS`. It warns when tuple structs are initialized with numbered field syntax and suggests tuple-call syntax when safe.

## Important APIs/data structures
The stateless `NumberedFields` pass matches struct expressions with numeric field identifiers. It tracks whether initializer expressions can have side effects and uses collected `(index, span)` pairs to build the tuple initializer suggestion.

## Control flow
`check_expr` filters `ExprKind::Struct` with at least one field and no base update. A digit as the first field ident indicates tuple-field syntax. The lint excludes type aliases or associated types because they cannot be called like constructors, skips expansions, parses all numeric field names, and only allows reordering if no side effects exist. It then emits a suggestion using the path snippet and field expression snippets in index order.

## Dependencies
The lint depends on HIR struct literal data, resolution to avoid aliases, expression side-effect checks, source snippets with context, and rustc applicability.

## Integration points
`lib.rs` registers it as a late pass named `NumberedFields`. It is a syntax/style lint and does not inspect tuple struct definitions directly beyond expression resolution.

## Risks
Suggestion safety hinges on side-effect detection and field order. It avoids base update syntax and macro expansions because the numbered-field form may be the only macro-compatible syntax for all structs.

## Test/build signals
Tests should cover ordered and unordered tuple field initializers, side-effecting expressions, type aliases, base initializers, macro-generated code, and formatting preservation. Build risks include HIR `StructTailExpr` or field ident APIs changing.
