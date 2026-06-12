# Research: sources/newlib-cygwin/libgloss/arc/arc-main-helper.c

## Purpose

`arc-main-helper.c` provides a replaceable implementation of `__setup_argv_and_call_main()` that fetches program arguments from the selected backend before entering user `main`.

## Important APIs and Data Structures

Important APIs are external `_argc()`, `_argvlen(int)`, `_argv(int,char *)`, `_setup_low_level()`, and `main(int,char **)`. It uses stack allocation through `alloca()` for the argv vector and argument strings.

## Control Flow

The helper queries argc, allocates an argv pointer array when argc is positive, loops over arguments asking the backend for each buffer length and string, terminates the vector with NULL, runs low-level setup, and calls `main(i, argv)` with the number of successfully copied arguments.

## Dependencies

It depends on backend implementations from hostlink or UART stubs, `alloca`, and the ARC startup object calling this symbol after constructors/profiling setup.

## Integration Points

The file overrides the weak default helper in `crt0.S` when linked. It integrates argument transfer and board/runtime setup into the final step before application code.

## Risks

Bad backend lengths can overuse stack via `alloca`. If `_argv` fails mid-loop, `main` receives only copied arguments. `_setup_low_level` runs after argument copying, so backends requiring setup for argument transfer must not depend on it.

## Test and Build Signals

Build signals are `arc-main-helper.o` installed by the make fragment. Runtime signals include expected argc/argv under hostlink and safe zero-argument behavior under stubs.
