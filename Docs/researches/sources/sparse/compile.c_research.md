# Research: sources/sparse/compile.c

## Purpose

`compile.c` is a small command-line client that wires the Sparse library to the direct x86 backend declared in `compile.h` and implemented by `compile-i386.c`. It parses input files, expands symbols, and emits backend output for each translation unit.

## Important APIs/Data Structures

- `main()` is the executable entry point.
- `clean_up_symbols(struct symbol_list *list)` expands each symbol with `expand_symbol()` and emits it with `emit_one_symbol()`.
- `struct string_list *filelist` receives input files from `sparse_initialize()`.
- `struct symbol_list *list` represents parsed symbols returned by `sparse_initialize()` and `sparse(file)`.

## Control Flow

`main()` sets `bits_in_bool = 8`, initializes Sparse with command-line arguments, and emits symbols returned during initialization. It then iterates every file from `filelist`, extracts a basename, parses the file with `sparse(file)`, calls `emit_unit_begin(basename)`, emits all symbols via `clean_up_symbols()`, and finishes the unit with `emit_unit_end()`.

## Dependencies

The driver includes standard headers plus `lib.h`, `allocate.h`, `token.h`, `parse.h`, `symbol.h`, `expression.h`, and `compile.h`. It depends on Sparse initialization/parsing, symbol expansion, and the compile backend's emission functions.

## Integration Points

This file is the integration layer between the front end and `compile-i386.c`. The initialization symbol list is emitted before per-file emission, while each file receives explicit unit begin/end calls so backend output can include `.file`, `.ident`, and deferred global declarations.

## Risks

The driver assumes the backend can consume all expanded symbols and does not do backend capability filtering. It also does not run allocation-stat diagnostics unless the disabled `#if 0` block is manually enabled. If `sparse_initialize()` returns symbols that should not be emitted as object code, this driver will still pass them through.

## Test/Build Signals

Build success requires linking with the Sparse library and the backend implementing `compile.h`. Runtime smoke tests should invoke the resulting executable on simple C files and confirm per-file assembly output begins with `.file`, ends with `.ident`, and includes expected symbols.
