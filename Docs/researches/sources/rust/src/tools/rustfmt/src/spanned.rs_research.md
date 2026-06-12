# Research: sources/rust/src/tools/rustfmt/src/spanned.rs

## Purpose
This file defines a local `Spanned` trait that returns spans including outer attributes where relevant.

## Important APIs/data structures
`Spanned` has a single `span` method. Helper macros implement attribute-aware spans for many AST structs. Implementations cover boxed nodes, rustc `Spanned<T>`, statements, patterns, types, arms, parameters, generic components, macro args, meta item inners, precise capturing args, and range operands.

## Control flow
Most implementations return the AST span widened to include leading outer attributes. Statement spans are adjusted by statement kind so attributes on items, locals, expressions, or macro statements are included.

## Dependencies
It depends on rustc AST types, `MacroArg`, `RangeOperand`, `mk_sp`, and attribute helpers such as `outer_attributes`.

## Integration points
List itemization, overflow formatting, reordering, and general rewrites use `Spanned` to determine source ranges for comments, separators, and skipped code.

## Risks
Incorrect span widening can drop comments or attributes from rewrites. New AST variants or fields may need updated implementations, especially for evolving generic and field syntax.

## Test/build signals
Signals include formatting tests with attributes on expressions, fields, params, arms, macro args, generic params, and statements; comment preservation around those nodes is especially relevant.
