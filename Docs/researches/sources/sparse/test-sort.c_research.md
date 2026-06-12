# Research: sources/sparse/test-sort.c

## Purpose
Pointer-list sort stress test. It builds a randomized `ptr_list`, sorts it, mutates list block occupancy and values, then sorts again.

## Important APIs/Data Structures
Important entry points and structures visible in this file include: ptr_list, int_cmp, MIN, main, atoi, srand, rand, malloc, add_ptr_list, sort_list. The program works with Sparse lists, symbols, tokens, or linear IR depending on the specific test client.

## Control Flow
`main()` initializes Sparse command-line handling, obtains a file list, processes each file, and emits a diagnostic, symbol, token, IR, GUI, or sorting-oriented view. Helper callbacks prepare symbols or format output before the final test-specific reporting step.

## Dependencies
Includes: "lib.h", "allocate.h", <stdio.h>, <stdlib.h>. It depends on the Sparse library initialization/parsing stack and, for specialized drivers, on modules such as dissect, linearize, flow, AST view, allocation, or pointer-list sorting.

## Integration Points
The file builds as a standalone test utility used by validation `check-command` lines or manual debugging. It exposes intermediate compiler stages so validation fixtures can compare parser, lexer, type, IR, or unSSA behavior.

## Risks
Output is intentionally textual and therefore sensitive to formatting changes in Sparse display helpers. It also assumes Sparse global options are initialized before per-file processing.

## Test/Build Signals
Build the corresponding test binary and run it on validation inputs. Relevant signals are successful compilation, expected textual output, and clean return status unless the driver deliberately returns `has_error`.
