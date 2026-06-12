# Research: sources/llvm-project/polly/lib/External/isl/isl_arg.c

## Purpose

This file implements isl's declarative command-line argument system. Given `struct isl_args` and `struct isl_arg` declarations from `isl/arg.h`, it initializes option storage, frees option-owned allocations, prints help/version text, and parses command-line arguments into an application-provided options struct.

## Important APIs/Data Structures

- `isl_args_set_defaults` initializes all declared option fields, including recursive child option groups.
- `isl_args_free` releases strings, string lists, user payloads, recursively allocated child options, and the options struct.
- `isl_args_parse` parses `argv`, updates option storage, removes consumed arguments from `argv`, handles help/version, and returns the remaining argc.
- `isl_arg_str_list_append` grows a string-list option.
- `struct isl_prefixes` tracks up to ten ancestor prefixes for nested child options, allowing names like `--parent-child-option`.
- The parser supports choice, flags, bool, int, long, unsigned long, string, string-list, positional arg, child, user, alias, footer, and version declaration types.

## Control Flow

Default initialization iterates over the declaration array until `isl_arg_end`, dispatching by type. Child options either reuse the parent option storage or allocate a separate child options object. String defaults are duplicated so they can be freed uniformly.

Help printing walks visible declarations, prints option forms, wraps help text, displays defaults, then recursively prints child option groups with accumulated prefixes. It appends version and help entries when applicable and exits immediately.

Parsing begins by scanning for `--version` or `-V` if any declaration supplies a version callback. It then processes remaining arguments in place. Positional arguments are assigned to declared `isl_arg_arg` fields; option-like arguments are checked for help, then dispatched through `parse_option`. Each type-specific parser uses `skip_name` to match short names, long names, single-dash long names, aliases, and nested prefixes. Parsed arguments are removed from `argv` with `drop_argument`; unrecognized or extra arguments either remain or terminate the process depending on `ISL_ARG_ALL`.

Boolean parsing also recognizes `--no-...` for long options, and optionally parses a numeric 0/1 argument for declarations with `ISL_ARG_BOOL_ARG`. Long options may use `--name=value` or a following argument depending on type.

## Dependencies

- Standard C allocation, I/O, and string APIs.
- Public declarations and flags from `isl/arg.h`.
- `isl/ctx.h` and `isl_config.h`.
- Callback hooks embedded in declarations, including user init/clear, choice/bool/long setters, and version printers.

## Integration Points

This file is used by isl command-line tools and embedding utilities that declare options through `ISL_ARG_*` macros. It mutates `argv` so callers can process leftover non-isl options after parsing when `ISL_ARG_ALL` is not set. Child option prefixing integrates nested libraries or subsystems into one flat command-line namespace.

## Risks

- Several error conditions call `exit`, so this parser is not a non-terminating library parser in all modes.
- Prefix depth is capped at ten; deeply nested child declarations terminate the process.
- `parse_int_option` accepts `--name=value` through `atoi` without validating trailing characters, while following-argument parsing uses `strtol` validation.
- Allocation failures in some string duplication paths can lead to null stored values; callers need to handle parse failure or missing options.
- In-place `argv` compaction means callers must not assume original argument positions after parsing.

## Test/Build Signals

- Tests should cover defaults/freeing, help output formatting, aliases, child prefixes, `--no-` booleans, bool numeric arguments, `--name=value` versus following-argument forms, flag combinations, string-list accumulation, version callbacks, positional arguments, and `ISL_ARG_ALL` strict mode.
- Build signals include successful compilation against declaration macros in `isl/arg.h` and availability of `isl_memrchr` fallback behavior.
