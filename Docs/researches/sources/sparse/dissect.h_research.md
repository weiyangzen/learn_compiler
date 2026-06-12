# Research: sources/sparse/dissect.h

## Purpose

`dissect.h` declares the reporting interface for the source dissection walker implemented in `dissect.c`.

## Important APIs/Data Structures

- Usage flag constants: `U_R_AOF`, `U_W_AOF`, `U_R_VAL`, `U_W_VAL`, `U_R_PTR`, and `U_W_PTR`.
- `struct reporter` contains four callbacks for symbol definitions, member definitions, symbol uses, and member uses.
- `extern struct symbol *dissect_ctx` exposes the current dissection context.
- `sym_is_local(struct symbol *sym)` returns whether a symbol's scope is not top-level.
- `dissect(struct reporter *, struct string_list *)` runs the walker.

## Control Flow

The header has no complex control flow. Clients fill a `struct reporter`, initialize Sparse enough to have a file list, and call `dissect()`.

## Dependencies

It includes `stdio.h`, `parse.h`, `expression.h`, and `scope.h`, so users receive Sparse symbols, positions, expressions, scopes, and list types. `sym_is_local()` depends on `toplevel()`.

## Integration Points

The callbacks form the contract between the dissection engine and external tools. The usage flags encode whether a reported entity is read, written, addressed, or used through a pointer.

## Risks

Callback pointers are not documented as optional in the header; callers should provide all callbacks or ensure the implementation does not call null function pointers. Because `dissect_ctx` is global, nested or parallel dissection would require care.

## Test/Build Signals

A compile signal is successful inclusion by a client defining reporter callbacks. Runtime signals are callback invocations for known source constructs and correct `sym_is_local()` behavior for local declarations vs top-level symbols.
