# Research: sources/newlib-cygwin/libgloss/bfin/_exit.c

## Purpose
This file provides the Blackfin board-support `_exit` implementation for programs that need to stop execution without returning.

## Important APIs/Data Structures
The only exported API is `void _exit(int rc)`. The return code is accepted but unused.

## Control Flow
`_exit` enters an infinite loop and repeatedly executes the Blackfin `EXCPT 0;` instruction through volatile inline assembly.

## Dependencies
It includes `<_ansi.h>` and depends on Blackfin exception/trap behavior. There is no C library dependency beyond the declaration environment.

## Integration Points
`Makefile.inc` includes this file in `libbfinbsp.a`. Startup files call `_exit` after `main` returns, so this is the terminal path for board programs.

## Risks
The exit code is discarded. Runtime behavior depends on whether a simulator, debugger, or monitor handles `EXCPT 0`; otherwise the program loops forever.

## Test/Build Signals
Compile checks validate inline assembly support for the target. Runtime/simulator tests should confirm `EXCPT 0` is recognized as program termination or a debuggable trap.
