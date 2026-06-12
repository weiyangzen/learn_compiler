# Research: sources/llvm-project/polly/lib/External/isl/include/isl/arg.h

## Purpose
`arg.h` declares isl's lightweight command-line option description and parsing framework. It lets clients describe option layouts with macros and parse arguments into an options struct.

## Important APIs/Data Structures
Core structures are `isl_arg_choice`, `isl_arg_flags`, `isl_arg`, and `isl_args`. `enum isl_arg_type` covers end markers, aliases, positional args, booleans, child groups, choices, flags, footer text, integer types, strings, string lists, version handlers, and user lifecycle hooks. Macros such as `ISL_ARGS_START`, `ISL_ARG_BOOL`, `ISL_ARG_INT`, `ISL_ARG_STR`, `ISL_ARG_CHILD`, `ISL_ARG_FLAGS`, and `ISL_ARG_DEF` generate descriptor arrays and boilerplate allocation/free/parse helpers.

## Control Flow
This header only declares data and helper functions. At runtime, clients define an `isl_args` descriptor array, call `isl_args_set_defaults()`, `isl_args_parse()`, and `isl_args_free()`, and optionally use generated wrappers from `ISL_ARG_DEF`.

## Dependencies
It includes `<stddef.h>` for `size_t` and `offsetof`, and `<stdlib.h>` for allocation in generated definitions. It relies on standard C designated initializers in the option macros.

## Integration Points
isl tools and libraries can define nested option groups and default values through this header. Setter callbacks for boolean, choice, and long options allow parsed values to update external state beyond struct fields.

## Risks
Macros store field offsets, so descriptors must match the exact options struct layout. `ISL_ARG_OFFSET_NONE` options depend on setter callbacks. Incorrect defaults or missing clear hooks for user/string-list options can leak or leave inconsistent state.

## Test/Build Signals
Compilation of option descriptor arrays validates macro syntax. Runtime parsing tests should cover defaults, aliases, hidden flags, child groups, string lists, version output, and error handling.
