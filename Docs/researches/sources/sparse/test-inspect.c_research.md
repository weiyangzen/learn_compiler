# Research: sources/sparse/test-inspect.c

## Purpose
GTK/AST viewer test client. It initializes Sparse, parses files, expands symbols, concatenates parsed symbol lists, and passes the result to `treeview_main()`.

## Important APIs/Data Structures
Important entry points and structures visible in this file include: symbol_list, symbol, string_list, expand_symbols, FOR_EACH_PTR, expand_symbol, END_FOR_EACH_PTR, main, gtk_init, setlocale, sparse_initialize, sparse, concat_symbol_list, treeview_main. The program works with Sparse lists, symbols, tokens, or linear IR depending on the specific test client.

## Control Flow
`main()` initializes Sparse command-line handling, obtains a file list, processes each file, and emits a diagnostic, symbol, token, IR, GUI, or sorting-oriented view. Helper callbacks prepare symbols or format output before the final test-specific reporting step.

## Dependencies
Includes: <stdarg.h>, <stdlib.h>, <stdio.h>, <string.h>, <ctype.h>, <unistd.h>, <fcntl.h>, <locale.h>, "lib.h", "allocate.h", "token.h", "parse.h", "symbol.h", "expression.h", "ast-view.h". It depends on the Sparse library initialization/parsing stack and, for specialized drivers, on modules such as dissect, linearize, flow, AST view, allocation, or pointer-list sorting.

## Integration Points
The file builds as a standalone test utility used by validation `check-command` lines or manual debugging. It exposes intermediate compiler stages so validation fixtures can compare parser, lexer, type, IR, or unSSA behavior.

## Risks
Output is intentionally textual and therefore sensitive to formatting changes in Sparse display helpers. It also assumes Sparse global options are initialized before per-file processing.

## Test/Build Signals
Build the corresponding test binary and run it on validation inputs. Relevant signals are successful compilation, expected textual output, and clean return status unless the driver deliberately returns `has_error`.
