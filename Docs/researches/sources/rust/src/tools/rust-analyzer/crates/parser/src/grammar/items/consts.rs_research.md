# Research: sources/rust/src/tools/rust-analyzer/crates/parser/src/grammar/items/consts.rs

## Purpose
This file parses `const`, `type const`, and `static` item forms, including names, mutability, generic const parameters, type ascription, initializer expressions, where clauses for consts, and semicolon termination.

## Important APIs and data structures
- `konst` parses `const` and accepts an optional leading `type`.
- `static_` parses `static`.
- `const_or_static` is the shared implementation and selects `CONST` or `STATIC` syntax node kind.

## Control flow
The shared parser consumes optional `mut`, accepts anonymous `_` only for consts, parses the name, warns on static generics, parses optional generic params, requires or diagnoses missing type ascription, parses optional initializer after `=`, parses an optional where clause only for consts, requires `;`, and completes the item.

## Dependencies
The module depends on generic params, types, expressions, and shared name helpers from the parent grammar.

## Integration points
`items.rs` dispatches const/static items and `type const` here. Trait/impl associated item lists reuse the same item dispatch, so associated consts also flow through this parser.

## Risks
`type const` is handled by eating `type`, so callers must only route valid lookahead forms. Generic static recovery emits an error but still calls generic param parsing, which is intentionally recovery-oriented. Const where clauses are allowed but static where clauses are not.

## Test/build signals
Inline tests cover const/static items, anonymous consts, generic consts, missing types, const where clauses, and invalid static where clauses. Item parser fixtures provide integration coverage.
