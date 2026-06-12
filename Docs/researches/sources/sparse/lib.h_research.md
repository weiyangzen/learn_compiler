# Research: sources/sparse/lib.h

## Purpose
`lib.h` is a central sparse front-end header defining common types, pointer-list aliases, diagnostics, parser entry points, preprocessing APIs, phase flags, and small list helpers.

## Important APIs/Data Structures
- `struct position` encodes stream, line, column, whitespace/newline, and expansion flags.
- Forward declarations cover identifiers, tokens, symbols, statements, expressions, basic blocks, instructions, pseudos, and entrypoints.
- `DECLARE_PTR_LIST` aliases define symbol, statement, asm operand, expression, basic block, instruction, multijump, pseudo, ident, and string lists.
- Declares sparse APIs such as `sparse_initialize()`, `sparse()`, `sparse_keep_tokens()`, `__sparse()`, diagnostics, predefined macro helpers, and `report_stats()`.
- Inline helpers wrap list sizes, first/last accessors, concatenation, and additions.

## Control Flow
The header provides only inline list helpers and declarations. Runtime behavior is implemented across sparse library files, especially `lib.c`.

## Dependencies
It includes `compat.h`, `ptrlist.h`, `utils.h`, `bits.h`, and `options.h`, plus standard bool/stdlib/stddef headers.

## Integration Points
Almost every sparse source includes `lib.h` for shared types, list names, diagnostics, and parser entry points. `linearize.h` relies on `pseudo_t` and list declarations from this header.

## Risks
Because it is central, changes to `struct position`, list aliases, or diagnostic signatures have wide blast radius. Inline list helpers cast through generic `ptr_list`, so type safety depends on the surrounding macro discipline.

## Test/Build Signals
Full sparse build is the main signal after changes. Unit-level checks should include list helper behavior, diagnostics compilation, and clients using `sparse_initialize()`/`sparse()`.
