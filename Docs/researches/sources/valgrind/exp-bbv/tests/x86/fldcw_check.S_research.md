# Research: sources/valgrind/exp-bbv/tests/x86/fldcw_check.S

## Purpose
x86 assembly fixture validating exp-bbv recognition/counting of the `fldcw` floating-point control-word load instruction and nearby encodings.

## Important APIs/Data Structures
Exports `_start`. Data symbols include `saved_cw`, `cw`, `result`, `three`, and `error`. It uses x87 instructions (`fnstcw`, `fldcw`, `fldl`, `fistpl`) and OS-specific raw write/exit syscalls.

## Control Flow
The program first executes x87 constants with encodings similar to `fldcw` to catch false positives. It then performs `fldcw` using stack addressing, base registers, 8-bit offsets, and 32-bit offsets. A loop converts floating value `3.0` to an integer under round-to-zero control-word settings, checks the result, optionally prints an error, and exits with the converted value.

## Dependencies
Depends on x86/x87 instruction semantics, assembler OS defines, and raw syscall conventions for Linux, Darwin, FreeBSD, and Solaris.

## Integration Points
Built by the x86 exp-bbv makefile and run through `fldcw_check.vgtest`; stderr is compared to the expected error-free output.

## Risks
Different processors historically count `fldcw` differently in hardware performance counters, which is part of why this fixture exists. Any instrumentation matcher based only on byte prefixes can confuse similar `d9` encodings.

## Test/Build Signals
Passing signal is no printed "Error! Wrong result!" message and stable exp-bbv counts for the `fldcw` cases.
