# Research: sources/make/src/getopt1.c

## Purpose
`getopt1.c` provides the GNU long-option entry points `getopt_long()` and `getopt_long_only()`. It is a thin compatibility layer over `_getopt_internal()` and can elide itself when the host GNU C Library already exports the same interface version.

## Important APIs and Data Structures
The file defines `GETOPT_INTERFACE_VERSION` and conditionally `ELIDE_CODE` based on glibc's `_GNU_GETOPT_INTERFACE_VERSION`. Its exported functions are:

- `getopt_long(argc, argv, options, long_options, opt_index)`, which parses only `--long` long options.
- `getopt_long_only(argc, argv, options, long_options, opt_index)`, which also allows single-dash long options unless they match a short option.

Both functions use `struct option` from `getopt.h` and return the value produced by `_getopt_internal()`.

## Control Flow
At compile time the file includes `config.h` when available, includes `getopt.h`, normalizes `const` for non-ANSI compilers, and checks whether glibc can supply this code. When not elided, each public wrapper immediately calls `_getopt_internal()` with the same arguments plus a `long_only` flag of `0` or `1`.

The `#ifdef TEST` block contains a standalone exerciser that repeatedly calls `getopt_long()`, prints matched options and arguments, then prints remaining non-option arguments.

## Dependencies
The file depends on `getopt.h`, `stdio.h`, optional `config.h`, and optional glibc version headers. Its only parser dependency is `_getopt_internal()`, which is declared in `getopt.h` and implemented elsewhere.

## Integration Points
GNU Make command-line parsing can link these wrappers when the platform lacks a compatible libc implementation. On glibc systems with the expected interface version, `ELIDE_CODE` prevents duplicate definitions.

## Risks
The implementation assumes `_getopt_internal()` has GNU semantics compatible with the declarations in `getopt.h`. Build-time elision depends on glibc version macros; incorrect detection could either omit needed symbols or define duplicates. The single-dash behavior of `getopt_long_only()` is intentionally different from `getopt_long()` and can affect ambiguous option names.

## Test and Build Signals
Useful build signals include successful compilation in both elided and non-elided configurations. The `TEST` main can exercise digit short options, required long-option arguments, unknown options, and trailing operands, but normal project builds should not define `TEST`.
