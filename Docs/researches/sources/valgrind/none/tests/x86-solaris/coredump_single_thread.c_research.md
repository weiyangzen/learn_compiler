# Research: sources/valgrind/none/tests/x86-solaris/coredump_single_thread.c

## Purpose
Produces a single-thread Solaris/x86 core dump with known general and segment register state for mdb validation.

## Important APIs/Data Structures
Inline assembly reads segment registers, seeds EAX/EBX/ECX/EDX/ESI/EDI/ESP, then faults; `uint16_t` and noinline function boundaries are important.

## Control Flow
`main` calls `outer`, which calls `inner`; `inner` prints segment registers, corrupts registers with known values, writes through address `0x101`, and should fault before `ud2`.

## Dependencies
Depends on Solaris x86 signal/core behavior, Valgrind core writer, and mdb post-processing.

## Integration Points
Integrated with `coredump_single_thread_mdb`, which inspects status, registers, and stack from `vgcore.*`.

## Risks
Clobbering ESP is intentional and can confuse unwinding if Valgrind/mdb handling changes. Segment register values are normalized by the filter because they are platform-variable.

## Test/Build Signals
Expected runtime is a core-producing crash; post-test mdb output should show normalized known register values and stack frames.
