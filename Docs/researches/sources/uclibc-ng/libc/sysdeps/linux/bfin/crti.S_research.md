# Research: sources/uclibc-ng/libc/sysdeps/linux/bfin/crti.S

## Purpose
Provides bfin C runtime startup or init/fini section prologue/epilogue assembly needed before and after user C code runs.

## Important APIs / Data Structures
Assembly/exported symbols: `__init`, `__fini`.

## Control Flow
Startup assembly receives the kernel entry stack, aligns/registers argc/argv/envp and init/fini hooks, calls `__uClibc_main` or provides init/fini section framing, and should never return to the kernel entry point.

## Dependencies
Dependencies are mostly implicit assembler, linker, compiler, and uClibc ABI conventions rather than C includes in this file.

## Integration Points
Exports or defines `__init`, `__fini` for libc internals, public ABI symbols, or linker-visible startup/runtime entry points in the bfin port.

## Risks
Startup and relocation code runs before normal libc safety nets, so GOT, stack, and init/fini mistakes can prevent any program from starting.

## Test / Build Signals
Build signal: compile or assemble this file as part of a uClibc-ng `bfin` target build. Runtime signal: execute a dynamically linked hello-world and constructor/destructor test for this architecture/ABI. No source-local test harness is present in the listed file.
