# Research: sources/valgrind/none/tests/args.c

## Purpose
This simple test records how command-line arguments are delivered to a Valgrind none-tool test process. It provides a stable stdout oracle for argv ordering and quoting-sensitive cases configured by the `.vgtest` file.

## Important APIs/Data Structures
The only API is `main(int argc, char* argv[])`. It iterates over `argv` and prints each argument index and value using backticks around the argument string.

## Control Flow
`main()` loops from zero to `argc - 1`, prints `arg <i>: `<value>'` for each entry, and exits zero.

## Dependencies
The file depends only on `<stdio.h>` and the C runtime's argv contract.

## Integration Points
The top-level none-tests makefile distributes `args.stderr.exp`, `args.stdout.exp`, and `args.vgtest`, and includes `args` in `check_PROGRAMS`.

## Risks
The source itself is low risk; most behavior depends on the harness arguments. Any formatting change will break expected stdout. It does not validate environment variables or argument memory beyond printing strings.

## Test/Build Signals
Success is exact stdout matching the harness-provided argument list. Build success requires only a normal C compiler.
