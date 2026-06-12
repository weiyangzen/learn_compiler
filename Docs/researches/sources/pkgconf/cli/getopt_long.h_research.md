# Research: sources/pkgconf/cli/getopt_long.h

## Purpose
`getopt_long.h` declares pkgconf's local getopt-compatible API and option descriptor structure. It shields the rest of the CLI from platform differences in system getopt declarations.

## Important APIs and Data Structures
The header defines `no_argument`, `required_argument`, and `optional_argument`. `struct pkg_option` contains a long option name, argument mode, optional `uint64_t *flag` target, and `uint64_t val`. Public functions are `pkg_getopt_long()`, `pkg_getopt_long_only()`, and `pkg_getopt()`. It also declares the global parser variables `pkg_optarg`, `pkg_optind`, `pkg_opterr`, `pkg_optopt`, and `pkg_optreset`.

## Control Flow
This header has no runtime control flow. It defines the data contract consumed by `getopt_long.c` and by option tables in CLI tools. When `flag` is non-NULL, the implementation updates the pointed-to flag word; when `flag` is NULL, it returns `val` to the caller's switch statement.

## Dependencies
The header only requires `<stdint.h>` for `uint64_t`. It is included by CLI entry points and helper tools that need long-option parsing.

## Integration Points
`cli/main.c`, `cli/bomtool/main.c`, and `cli/spdxtool/main.c` all build `struct pkg_option` arrays against this type. Because `val` is 64-bit, the same descriptor can represent both command return codes and bitmask values used in `want_flags`.

## Risks
The API resembles GNU `struct option` but differs in the flag pointer type and OR behavior implemented in `getopt_long.c`. Accidentally mixing it with system `getopt_long()` assumptions can produce incorrect option state. The global variables also make nested parsing unsafe without reset discipline.

## Test and Build Signals
Compile-time validation comes from all CLI option tables. Behavior should be verified indirectly through command invocations that use flag-setting options, return-valued options, required arguments, and parser reset between separate tool runs.
