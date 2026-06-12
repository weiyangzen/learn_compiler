# Research: sources/rust/compiler/rustc_macros/src/visitable.rs

## Purpose

This derive helper emits AST visitor walking implementations for immutable and mutable traversal. It supports `Walkable` and `MutWalkable` generation for rustc AST-like data structures.

## Important APIs/data structures

`visitable_derive` builds both impls. Local closures `has_attr` and `get_attr` read `#[visitable(ignore)]` and `#[visitable(extra = ...)]` field metadata.

Generated impls target `crate::visit::Walkable<'__ast, __V>` and `crate::mut_visit::MutWalkable<__V>`.

## Control flow

The derive rejects unions, adds generic bounds, then generates two passes. The immutable pass binds fields by shared reference and emits `rustc_ast_ir::try_visit!(crate::visit::Visitable::visit(field, visitor, (extra)))`. The mutable pass binds by mutable reference and emits `crate::mut_visit::MutVisitable::visit_mut(field, visitor, (extra))`. Ignored fields emit no traversal.

## Dependencies

The macro uses `synstructure`, `quote`, and field attributes parsed by `syn`. Generated code depends on the consumer crate's `visit` and `mut_visit` modules plus `rustc_ast_ir` visitor result helpers.

## Integration points

This is part of rustc AST traversal code generation. Field-level `extra` metadata threads additional visitor context through both immutable and mutable traversal APIs.

## Risks

The derive assumes the expansion target has the expected module names. Field `extra` expressions are inserted directly and must type-check in both visitor modes. Ignoring fields can skip semantically important AST children.

## Test/build signals

Builds of AST crates deriving visitor traits catch most issues. Visitor-specific tests should verify that ignored fields and extra context are handled as expected.
