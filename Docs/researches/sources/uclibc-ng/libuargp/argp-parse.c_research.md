# Research: sources/uclibc-ng/libuargp/argp-parse.c

## Purpose
Provides the core hierarchical argp parser layered over reentrant getopt. It converts a tree of `struct argp` definitions into getopt short/long tables, invokes parser callbacks, handles non-option arguments, and injects default help/usage/version options.

## Important APIs/Data Structures
- Public API: `argp_parse` and helper `__argp_input` for help filters.
- Default option sets: `argp_default_options` for help/usage/program-name/HANG and `argp_version_options` for `--version`.
- `struct group` stores one argp node's parser, input/hook state, child input vector, parent relation, and short-option boundary.
- `struct parser` owns merged getopt tables, `_getopt_data`, group array, child input storage, and the active `struct argp_state`.
- `GROUP_BITS`, `USER_BITS`, and `USER_MASK` encode the owning group into long-option values.

## Control Flow
- `argp_parse()` optionally wraps the user argp with default and version child argps, then initializes a parser and repeatedly calls `parser_parse_next()` until completion.
- `calc_sizes()` computes storage needs; `parser_init()` allocates one storage block, builds option tables via `parser_convert()`, initializes `argp_state`, and sends `ARGP_KEY_INIT` to each group.
- `convert_options()` recursively appends short and long options, skips `OPTION_DOC`, handles aliases through the last non-alias option, and assigns child input slots.
- `parser_parse_next()` delegates option scanning to `_getopt_long_r` or `_getopt_long_only_r`, handles `--` quoting, and dispatches options or non-options.
- `parser_parse_opt()` routes short options by the `short_end` boundary and long options by encoded group id; `parser_parse_arg()` tries `ARGP_KEY_ARG` then `ARGP_KEY_ARGS` across groups.
- `parser_finalize()` emits `NO_ARGS`, `END`, `SUCCESS`, `ERROR`, and `FINI` lifecycle callbacks, returns `end_index`, and frees storage.

## Dependencies
Depends on `<argp.h>`, `<getopt.h>`, `<bits/getopt_int.h>`, libc allocation/string/unistd APIs, and help/version globals implemented in neighboring libuargp files.

## Integration Points
This is the implementation behind applications using `argp_parse`. It calls `argp_state_help`, `argp_error`, version globals from `argp-pv.c`/`argp-pvh.c`, and stores state consumed by `argp-help.c` through `__argp_input`.

## Risks
Long-option key encoding steals high bits from user option values, so unusual large key values can collide or truncate. Allocation is one monolithic block with pointer arithmetic; size miscalculation would corrupt parser state. The default hidden `--HANG` intentionally sleeps for debugger attachment and must remain hidden. Rewinding `state.next` can re-enable getopt and needs careful user parser behavior.

## Test/Build Signals
Build needs uClibc's reentrant getopt internals. Tests should cover default option injection, `ARGP_NO_HELP`, child parsers with propagated input, aliases, optional arguments, `ARGP_IN_ORDER`, `ARGP_NO_ARGS`, `ARGP_LONG_ONLY`, `ARGP_PARSE_ARGV0`, `--`, `end_index`, and all lifecycle callback keys.
