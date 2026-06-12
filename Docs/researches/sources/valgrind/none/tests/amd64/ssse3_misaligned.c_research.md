# Research: sources/valgrind/none/tests/amd64/ssse3_misaligned.c

## Purpose
This test checks that an SSSE3 instruction with an aligned-memory requirement faults on misaligned memory, while the aligned case succeeds. It specifically uses `pabsb` from memory into an XMM register.

## Important APIs/Data Structures
`maybe_fault(int delta)` allocates a 16-byte-aligned 32-byte buffer with `memalign16`, zeroes it, and executes `pabsb (%0), %%xmm7` using `x + delta`. `handler()` validates the expected signal and prints the final marker.

## Control Flow
`main()` installs a SIGSEGV handler, or SIGBUS on FreeBSD, prints the expected sequence marker, calls `maybe_fault(0)` for the aligned load, then calls `maybe_fault(5)` for the misaligned load. If no signal occurs, it prints a failure message.

## Dependencies
The file depends on `tests/malloc.h`, standard C headers, signal handling, GCC inline assembly, and SSSE3 `pabsb`.

## Integration Points
The amd64 makefile distributes `ssse3_misaligned.stderr.exp` and `.vgtest`, and conditionally builds `ssse3_misaligned`.

## Risks
Signal type differs by OS, handled only for FreeBSD versus others. The test assumes `pabsb` memory form faults when misaligned, so hardware/translation behavior must match the architectural expectation. The success signal is on stderr, not stdout.

## Test/Build Signals
Expected stderr includes `one`, `two`, and `three`, with process exit from the signal handler before the failure line.
