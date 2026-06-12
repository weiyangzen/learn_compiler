# Research: sources/sparse/symbol.c

## Purpose
`symbol.c` implements symbol lookup, binding, type examination, C type initialization, struct/union layout, array sizing, declaration matching, and special restricted/fouled type handling.

## Important APIs/Data Structures
Exports include `access_symbol()`, `lookup_symbol()`, `alloc_context()`, `alloc_symbol()`, `merge_type()`, `examine_symbol_type()`, `examine_pointer_target()`, `get_type_name()`, `create_fouled()`, `befoul()`, `check_declaration()`, `bind_symbol_with_scope()`, `bind_symbol()`, `create_symbol()`, `init_symbols()`, and `init_ctype()`. Global symbols define abstract integer/FP types, C builtin types, pointer variants, const/volatile variants, and builtin identifiers from `ident-list.h`.

## Control Flow
Type examination is dispatched by `examine_symbol_type()`. Struct/union examination walks members, examines member types, propagates anonymous qualifiers, tracks max alignment, flexible arrays, and lays out offsets or bitfields. Arrays compute bit size from constant size expressions or initializer counts. Node types inherit base size, alignment, signedness, and implicit unsized-array sizes. Binding inserts a symbol into an identifier's namespace chain and assigns scope plus top-level modifiers.

## Dependencies
The file depends on Sparse allocation, token, parser, scope, expression, evaluator, target configuration, diagnostics, and global type-size variables.

## Integration Points
Parsing and evaluation allocate and bind symbols through this file. Type predicates in `symbol.h`, printers in `show-parse.c`, linearization, target initialization, and diagnostics all rely on the initialized global ctype objects.

## Risks
Layout code is width/alignment-sensitive, especially bitfields and flexible arrays. `examine_symbol_type()` marks `examined` early, so recursive types avoid loops but partially examined state must remain coherent. `bind_symbol_with_scope()` reports reserved word misuse and already-bound internal errors. There is a duplicated prototype-looking line before the `bind_symbol_with_scope()` definition in the local file, which is a build risk if not accepted by the compiler as written.

## Test/Build Signals
Tests should cover struct/union layout, packed and zero-width bitfields, flexible arrays, implicit array sizes from string and initializer lists, `typeof`, shadow warnings, extern/static redeclarations, builtin ctype initialization, and target-specific type overrides.
