# Research: sources/newlib-cygwin/winsup/testsuite/libltp/lib/open_flags.c

## Purpose
This helper converts between symbolic `open(2)` flag names and integer bitmasks. It supports parsing comma-separated names for test inputs and formatting bitmasks for diagnostics.

## Important APIs and Data Structures
- `parse_open_flags(char *string, char **badname)` returns a bitmask or `-1`.
- `openflags2symbols(int openflags, char *sep, int mode)` returns a static string of symbolic names.
- `struct open_flag_t` maps `symbol` strings to `flag` integer values.
- `Open_flags[]` is conditionally populated with platform-visible flags such as `O_RDONLY`, `O_WRONLY`, `O_SYNC`, `O_CREAT`, `O_LARGEFILE`, and Cygwin/legacy platform variants when defined.
- `Open_symbols[512]` is the static formatting buffer.

## Control Flow
`parse_open_flags` walks the input string by comma separators, temporarily replacing each comma or terminator with `'\0'`, then linear-searches `Open_flags`. It restores the character before moving to the next token. `openflags2symbols` treats the absence of `O_WRONLY` and `O_RDWR` as `O_RDONLY`, then scans all non-`O_RDONLY` mappings and appends symbols whose bits are fully present. If unknown bits remain and `mode == 1`, it appends `UNKNOWN`.

## Dependencies
- Standard headers for `stdio`, `unistd`, `fcntl`, `sys/param`, and `string`.
- Local `open_flags.h` for declarations.
- Compile-time availability of optional `O_*` macros controls the table.

## Integration Points
Tests and utilities can accept text flag lists in command lines or data files, then call `open(2)` with the resulting bitmask. Diagnostic paths can turn observed flags back into readable symbols.

## Risks
- `parse_open_flags` mutates the input string temporarily, so it cannot safely accept string literals on platforms where they are read-only.
- Formatting uses a single static buffer and `strcat`, making it non-reentrant and potentially overflow-prone if the flag table grows.
- `O_RDONLY` is commonly zero, requiring special-case behavior that may surprise bitwise scans.
- Empty tokens or trailing commas are treated as invalid symbols.

## Test/Build Signals
- A `UNIT_TEST` main can parse either numeric masks or symbol lists and print conversion results.
- Build coverage depends on platform-specific `O_*` definitions; missing definitions remove mappings at compile time.
