# Research: sources/yasm/libyasm/expr.h

## Purpose

`expr.h` declares libyasm's expression tree representation and public/internal manipulation APIs. It defines the item types used to model assembler expressions and the functions/macros that build, simplify, traverse, inspect, and extract expression components.

## Important APIs/Data Structures

- `yasm_expr__type` is a bitmask enum in canonical sorting order: register, integer, substitution, float, symbol, preceding bytecode, and nested expression.
- `yasm_expr__item` is a tagged union for expression leaves or nested expressions.
- `struct yasm_expr` stores a `yasm_expr_op`, source line, term count, and a flexible two-or-more term array.
- Factory APIs allocate temporary expression items and expression nodes: `yasm_expr_create`, `yasm_expr_precbc`, `yasm_expr_sym`, `yasm_expr_expr`, `yasm_expr_int`, `yasm_expr_float`, and `yasm_expr_reg`.
- Construction macros wrap common tree, unary branch, and identity expression creation.
- Simplification is exposed through `yasm_expr__level_tree()` and `yasm_expr_simplify()`.
- Query/extraction APIs include integer/symbol/register getters, segment-offset and WRT extraction, debug printing, size/segment inference, containment tests, traversal, term ordering, bytecode-distance substitution, and substitution replacement.

## Control Flow

Callers usually create leaf items, pass them to `yasm_expr_create()` or one of the macros, then eventually simplify or finalize through `yasm_expr_simplify()` or a more specialized `yasm_expr__level_tree()` call. APIs that accept `yasm_expr **` may replace the pointed-to tree, so callers are expected to keep the updated pointer.

Traversal APIs expose leaf-only in-order walks. They stop early when the callback returns nonzero, which is used by containment checks and substitution.

## Dependencies

This header depends on externally declared core types: `yasm_expr`, `yasm_expr_op`, `yasm_bytecode`, `yasm_symrec`, `yasm_intnum`, and `yasm_floatnum`. It also uses `uintptr_t`, `FILE`, and export decoration through `YASM_LIB_DECL`.

## Integration Points

Parsers use this interface to build expression trees. Numeric modules provide the integer and floating-point leaf semantics. Symbol and bytecode systems use symbol/precbc leaves for relocatable and relative expressions. Instruction and value layers consume simplification, extraction, and metadata queries to decide operand sizes, segments, and encodings.

## Risks

- Item factories return temporary owned items intended for immediate consumption by expression construction; retaining them as independent heap objects would be incorrect.
- Many APIs mutate and may reallocate trees, so stale pointers are a common hazard.
- `YASM_EXPR_PRECBC` has a header warning: it must be used carefully in paired distance contexts because value handling can only carry certain relative terms.
- The public structure layout exposes internals, so ABI users can accidentally depend on flexible allocation details.

## Test/Build Signals

Build coverage should confirm all users see consistent core type declarations and that macro wrappers compile under C compilers supported by the project. Behavioral tests should validate simplification, traversal callbacks, extraction, copy/destroy ownership, and expression metadata queries.
