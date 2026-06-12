# Research: sources/sparse/evaluate.h

## Purpose

`evaluate.h` declares Sparse's semantic evaluation interface for expressions, statements, symbol lists, and function-call arguments.

## Important APIs/Data Structures

- Forward declarations: `struct expression`, `struct expression_list`, `struct statement`, `struct symbol`, and `struct symbol_list`.
- `evaluate_expression()` returns an expression's type symbol or `NULL`.
- `evaluate_statement()` returns a statement's resulting type, mainly useful for expression/compound statements.
- `evaluate_symbol_list()` evaluates a list of declarations/definitions.
- `evaluate_arguments()` evaluates and coerces function-call arguments against a prototype list.

## Control Flow

Callers typically parse symbols, call `evaluate_symbol_list()`, and then consume typed ASTs. More focused callers can evaluate individual expressions, statements, or argument lists when constructing or validating AST fragments.

## Dependencies

The header uses only opaque type declarations. The implementation requires full parser, symbol, target, and expression internals.

## Integration Points

This is the public contract used by clients that need semantically checked ASTs before expansion, linearization, code generation, or source analysis.

## Risks

The header does not state that evaluation mutates AST nodes, inserts implicit casts, and may emit diagnostics. Callers that retain pre-evaluation node assumptions can be surprised.

## Test/Build Signals

Header inclusion should compile without pulling full AST definitions. Integration tests should verify that after calling these APIs, nodes have populated `ctype` fields and expected implicit conversions.
