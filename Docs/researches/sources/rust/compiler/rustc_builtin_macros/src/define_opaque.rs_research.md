# Research: sources/rust/compiler/rustc_builtin_macros/src/define_opaque.rs

## Purpose
Implements an attribute that marks functions, consts, and statics as defining specific opaque type aliases.

## Important APIs/Data Structures
- `expand` is the attribute entry point.
- It locates mutable `define_opaque` fields on eligible AST nodes.
- Attribute list entries are collected as `(DUMMY_NODE_ID, ast::Path)` pairs.

## Control flow
The expander matches the annotatable against item, associated item, or statement-item forms and accepts functions, consts, and statics. It requires the attribute to be a list. Each list entry must be a word meta item naming a path; valid paths are collected into the target node's `define_opaque` field. Invalid targets or entries emit diagnostics and the original item is returned.

## Dependencies
Uses rustc AST item/assoc-item/statement structures, `Annotatable`, `ExtCtxt`, and `Span`.

## Integration points
Feeds opaque type definition metadata into later compiler phases through AST fields on functions/consts/statics. It supports both free and associated items and item statements.

## Risks
Target matching must stay aligned with AST fields that carry `define_opaque`. Accepting non-word meta items would create malformed paths. Diagnostics currently use direct string messages rather than typed local errors.

## Test/build signals
Tests should cover valid functions, consts, statics, associated items, statement items, invalid item kinds, missing list syntax, and malformed list entries.
