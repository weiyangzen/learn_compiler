# Research: sources/uclibc-ng/libuargp/argp-help.c

## Purpose
Implements GNU argp help and diagnostic output for uClibc's libuargp. It formats short usage, full option help, pre/post documentation, bug-report text, and parser error/failure messages for hierarchical `struct argp` trees.

## Important APIs/Data Structures
- Public entry points: `argp_help`, `argp_state_help`, `argp_error`, `argp_failure`, `__argp_short_program_name`.
- `struct uparams` and `ARGP_HELP_FMT` parsing control output columns, wrapping margin, and duplicate argument display.
- `struct hol`, `struct hol_entry`, and `struct hol_cluster` model a flattened, sortable help-option list while preserving argp child clustering.
- Formatting is delegated to `argp_fmtstream_t` via `__argp_make_fmtstream`, margin setters, `__argp_fmtstream_printf`, `puts`, `putc`, and `write`.

## Control Flow
- `_help()` is the central dispatcher: it locks the stream, reads `ARGP_HELP_FMT`, builds a hierarchical option list when needed, emits usage, docs, help text, bug address, and frees formatter/list storage.
- `argp_hol()` recursively walks `argp->children`; `make_hol()` groups aliases; `hol_append()` merges child lists while honoring short-option shadowing; `hol_sort()` orders entries for display.
- `hol_usage()` emits compact usage in three passes: grouped short options without args, short options with args, then long options.
- `hol_help()` prints detailed options through `hol_entry_help()`, using `print_header()`, `comma()`, `arg()`, and optional `help_filter` callbacks.
- `argp_doc()` splits documentation around vertical-tab (`\v`) into pre/post sections and applies `help_filter` keys.
- `argp_state_help()`, `argp_error()`, and `argp_failure()` decide whether to print or exit based on `ARGP_NO_ERRS`, `ARGP_NO_EXIT`, and help flags.

## Dependencies
Depends on `<argp.h>`, `argp-fmtstream.h`, libc allocation/string/ctype/stdio APIs, `dgettext` fallback macros, `program_invocation_short_name` when enabled, and `__argp_input()` supplied by `argp-parse.c`.

## Integration Points
Called by the default parser in `argp-parse.c` for `--help`, `--usage`, parser errors, and version error handling. User argp definitions can influence output through `argp_domain`, `args_doc`, `doc`, `children`, `options`, and `help_filter`.

## Risks
The code uses `assert()` after several allocations, so non-debug builds may not handle OOM consistently. `ARGP_HELP_FMT` mutates global `uparams` once per help call and is not thread-isolated. Help sorting and shadowing rely on option arrays being well-formed, especially aliases following real options. User `help_filter` return ownership must match argp expectations or leaks/double-frees are possible.

## Test/Build Signals
Build requires libuargp formatter support and argp headers. Useful tests cover `--help`, `--usage`, hidden/alias/doc options, nested child argps, `ARGP_HELP_FMT` variants, translated domains, help filters, and `ARGP_NO_EXIT`/`ARGP_NO_ERRS` behavior.
