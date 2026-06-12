# Research: sources/sparse/dissect.c

## Purpose

`dissect.c` walks parsed Sparse symbols, statements, expressions, and initializers to report symbol definitions, member definitions, and symbol/member usages. It is a source analysis helper driven by callbacks in `struct reporter`.

## Important APIs/Data Structures

- Public API: `dissect(struct reporter *rep, struct string_list *filelist)`.
- Global context: `struct symbol *dissect_ctx`, used to track the currently dissected object or function.
- Internal usage bitmask type `usage_t`, with read/write/address-of/value/pointer usage modes based on `U_*` flags from `dissect.h`.
- `struct reporter` callbacks are invoked through `r_symdef`, `r_memdef`, `r_symbol`, and `r_member`.
- Core walkers: `do_symbol()`, `do_sym_list()`, `do_statement()`, `do_expression()`, and `do_initializer()`.

## Control Flow

`dissect()` stores the reporter and iterates files with `do_file()`. Each file is parsed with `sparse_keep_tokens()`. In normal mode it reports only resulting symbols; when `dissect_show_all_symbols` is true it also walks file/global scope symbols from active input streams, including typedefs, macros, structs, unions, and ordinary symbols. Symbol walking reports definitions, descends into function bodies, declarations, initializers, struct/union members, statements, expressions, calls, dereferences, assignments, asm operands, and designators.

## Dependencies

The implementation includes `dissect.h`, which itself includes `parse.h`, `expression.h`, and `scope.h`. It depends on Sparse symbol and expression layouts, global scopes, `sparse_keep_tokens()`, token cleanup via `clear_token_alloc()`, `input_streams`, namespace constants, type modifiers, `bad_ctype`, built-in identifiers, and ptr-list macros.

## Integration Points

Clients provide a `struct reporter` to decide what to do with discovered definitions and usages. `dissect.h` exposes `sym_is_local()` for reporters that need to classify local vs top-level symbols. The walker reports implicit member uses for structs/unions and handles anonymous aggregate names through `deanon()`.

## Risks

The walker creates placeholder bad symbols for unresolved identifiers, mutates symbol flags such as `visited`, `inspected`, `kind`, and sometimes `ident`, and depends on global `reporter` and `dissect_ctx`. Usage-mode propagation is subtle, especially for arrays, functions, pointer dereferences, and address-of/deref cancellation. The macro `DO_2_LIST` assumes related list traversal shape for calls and arguments.

## Test/Build Signals

Tests should use a reporter that records callbacks and run `dissect()` on small sources covering definitions, local/global symbols, anonymous structs/unions, member access, pointer dereference, assignments, initializers with designators, function calls, returns, loops, switch/case, goto, and inline asm. Signals are callback order/content and correct usage flags for reads, writes, address-of, and pointer accesses.
