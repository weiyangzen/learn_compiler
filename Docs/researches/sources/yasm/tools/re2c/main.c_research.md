# Research: sources/yasm/tools/re2c/main.c

## Purpose
`main.c` is the command-line entry point for the embedded re2c executable. It parses options, opens input/output streams, initializes global state, and invokes parsing/code generation.

## Important APIs/Data Structures
- Defines global flags and state declared in `globals.h`.
- `OPTIONS` maps short/long options for `mbo_getopt()`.
- `usage()` prints help text.
- `mystrdup()` provides local string duplication.
- `main()` wires options, file handling, label storage, and `parse()`.

## Control Flow
`main()` rejects missing or malformed arguments, loops through options, sets generation flags, switches translation tables for `-e`, opens the input file or stdin, opens output or stdout, escapes backslashes in output filename for emitted `#line`, then calls `parse(f, output)`.

## Dependencies
It depends on `mbo_getopt.c`, `parse.c`/`parser.c` via `parse()`, DFA globals, and translation tables from `translate.c`.

## Integration Points
This file exposes all user-visible generator modes used by `code.c` and `actions.c`. Build files compile it into the internal `re2c` helper.

## Risks
`-v` prints version but does not exit, so invocation with only `-v` still falls through to usage unless a file is also supplied. Some allocations and file handles are not fully cleaned up on error paths. `-V` is handled in the switch but not listed in `OPTIONS`, making it unreachable with this option table.

## Test/Build Signals
Run `re2c --help`, `re2c -v <file>`, `re2c -o out.c <file>`, stdin mode, and flag combinations (`-b`, `-s`, `-d`, `-i`, `-f`, `-e`) to validate option and stream behavior.
