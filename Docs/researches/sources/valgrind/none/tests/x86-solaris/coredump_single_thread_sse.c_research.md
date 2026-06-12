# Research: sources/valgrind/none/tests/x86-solaris/coredump_single_thread_sse.c

## Purpose
Produces a Solaris/x86 core dump with known XMM register contents for mdb floating-point register validation.

## Important APIs/Data Structures
Inline assembly pushes immediate words onto the stack and loads them into `xmm0` through `xmm7` with `movups`, then faults through address `0x1`.

## Control Flow
`main` calls nested noinline functions; `inner` initializes XMM registers and causes SIGSEGV to force core generation.

## Dependencies
Depends on SSE support, Solaris x86 core files, Valgrind XMM register capture, and mdb `::fpregs`.

## Integration Points
Integrated with `coredump_single_thread_sse_mdb`, which extracts `%xmm` lines from the generated core.

## Risks
Instruction support and compiler flags are critical. Stack pushes are used to synthesize vector constants, so stack corruption before the fault would affect expected registers.

## Test/Build Signals
Expected signal is a crash with a core whose mdb `::fpregs` output contains the seeded XMM values.
