# Research: sources/sparse/expression.h

## Purpose
`expression.h` defines sparse's expression AST contract and declares expression parsing, constant extraction, cast folding, initializer parsing, and statement allocation APIs.

## Important APIs/Data Structures
- `enum expression_type` enumerates all AST node variants, including values, strings, symbols, types, unary/binary/logical/compare/assignment nodes, casts, calls, initializers, designators, `offsetof`, slices, and `_Generic`.
- `enum constexpr_flag` tracks C constant-expression classes (`CEF_INT`, `CEF_FLOAT`, `CEF_ENUM`, `CEF_CHAR`, `CEF_ICE`, `CEF_ACE`, `CEF_ADDR`) plus helper masks.
- `struct asm_operand` stores parsed inline-asm operands and constraint flags.
- `struct type_expression` models `_Generic` type-to-expression mappings.
- `struct expression` is a tagged union holding all AST payloads.
- Inline helpers `alloc_expression()` and `alloc_const_expression()` initialize AST nodes and constexpr flags.

## Control Flow
The header defines no complex runtime flow. It supplies constructors and declarations used by parser/evaluator/expander code. `lookup_type()` checks whether a token is a typedef-name in expression contexts.

## Dependencies
It includes `allocate.h`, `lib.h`, and `symbol.h`, and forward-declares expression lists. It also expects token, statement, symbol, ident, string, and allocator infrastructure from the sparse front end.

## Integration Points
This header is shared by parsing (`expression.c`, `parse.c`), semantic evaluation (`evaluate.c`), expansion (`expand.c`), inlining (`inline.c`), and linearization (`linearize.c`). Any AST layout change affects all those stages.

## Risks
The union layout relies on correct `type` discrimination; wrong field use can corrupt later passes. Constant-expression flags have implication rules documented in the file, and callers must preserve them when copying or folding nodes. Adding new expression types requires updates in parser, evaluator, expander, inliner, and linearizer switch statements.

## Test/Build Signals
Build failures usually appear as missing switch handling or field mismatches in expression users. Behavioral tests should parse and process every `enum expression_type`, including inline asm operands, generic expressions, initializers, and constant-expression flag propagation.
