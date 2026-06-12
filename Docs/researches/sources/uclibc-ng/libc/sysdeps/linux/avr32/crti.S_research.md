# Research: sources/uclibc-ng/libc/sysdeps/linux/avr32/crti.S

## Purpose
Provides avr32 C runtime startup or init/fini section prologue/epilogue assembly needed before and after user C code runs.

## Important APIs / Data Structures
This file is primarily declarative: its important interface is the macro/type definitions consumed by neighboring libc headers or assembler sources.

## Control Flow
Startup assembly receives the kernel entry stack, aligns/registers argc/argv/envp and init/fini hooks, calls `__uClibc_main` or provides init/fini section framing, and should never return to the kernel entry point.

## Dependencies
Dependencies are mostly implicit assembler, linker, compiler, and uClibc ABI conventions rather than C includes in this file.

## Integration Points
Integrated as an architecture-specific support file in the avr32 sysdeps directory; consumers rely on its macros or object code through libc build selection.

## Risks
Startup and relocation code runs before normal libc safety nets, so GOT, stack, and init/fini mistakes can prevent any program from starting.

## Test / Build Signals
Build signal: compile or assemble this file as part of a uClibc-ng `avr32` target build. Runtime signal: execute a dynamically linked hello-world and constructor/destructor test for this architecture/ABI. No source-local test harness is present in the listed file.
