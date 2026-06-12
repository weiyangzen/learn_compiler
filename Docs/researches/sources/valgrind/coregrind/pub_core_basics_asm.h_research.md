# Research: sources/valgrind/coregrind/pub_core_basics_asm.h

## Purpose
Provides the minimal include expected by every core assembly file.

## Important APIs/Data Structures
It exposes the assembly-level basics from `pub_tool_basics_asm.h` and autoconf settings from `config.h`.

## Control Flow
There is no C control flow. Assembly sources consume macros, platform configuration, and basic constants from the included headers.

## Dependencies
Depends on `pub_tool_basics_asm.h` and `config.h`.

## Integration Points
Dispatcher, syscall, signal trampoline, or other assembly sources use this as the stable core assembly prelude.

## Risks
Any change can affect all architecture assembly builds. Missing `config.h` settings can select wrong platform paths or omit required assembler definitions.

## Test/Build Signals
Architecture-specific assembly compilation is the main signal. Cross-platform build coverage is more important than runtime tests for this header.
