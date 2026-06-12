# Research: sources/uclibc-ng/libc/sysdeps/linux/tile/crt1.S

## Purpose

`crt1.S` is the Tile executable entry object that receives the initial kernel process stack and transfers control to libc startup.

## Important APIs and Data Structures

Visible declarations include macros `hw2_last_plt`, `hw1_plt`, `hw0_plt`, `types or tagged layouts none detected`, `functions none detected`, `and assembly/public labels _start`, `__data_start. Direct include inputs are features.h`, `sysdep.h`, `arch/abi.h`.

## Control Flow

Startup flow extracts `argc`, `argv`, `and environment from the initial stack`, `aligns the stack`, `prepares init/fini hooks`, `and calls __uClibc_main` or the architecture's libc startup entry.

## Dependencies

The assembly depends on the Tile calling convention, local assembler macros from `features.h`, `sysdep.h`, `arch/abi.h`, ELF symbol visibility directives, CFI annotations where present, and kernel syscall or process-start ABI rules encoded in the file.

## Integration Points

It integrates the Tile ABI with libc process startup or POSIX user-context APIs.

## Risks

This code is tightly coupled to register allocation, stack alignment, unwind metadata, errno conventions, and symbol aliasing. Instruction reordering can break ABI behavior without producing a compiler error.

## Test and Build Signals

Build signals are successful assembly and link for the target, expected hidden/public aliases in the symbol table, and no relocation surprises in shared builds. Runtime signals are focused ABI smoke tests for the entry point: context switch, clone/fork, startup, syscall error, or longjmp behavior as appropriate.
