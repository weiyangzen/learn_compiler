# Research: sources/valgrind/memcheck/tests/x86/pushpopmem.c

## Purpose
This test checks memory-to-memory transfer through x86 stack `push` and `pop` instructions for 32-bit and 16-bit values.

## Important APIs and Data Structures
It defines `do32(unsigned int)` and `do16(unsigned short)`, each allocating source and destination heap objects and using inline assembly to push a value loaded from one address and pop it into another.

## Control Flow
`main` calls `do32(0xCafeBabe)` and `do16(0xfeBa)`, then prints the returned destination values. Each helper allocates, initializes source, runs assembly, reads destination, frees both objects, and returns.

## Dependencies
It depends on x86 stack instructions, libc allocation, and asserts for allocation success.

## Integration Points
Expected stdout verifies Valgrind's instruction semantics for `pushl`/`popl` and `pushw`/`popw` memory operands.

## Risks
Inline assembly clobber lists must remain correct. The test assumes stack operations do not disturb compiler-managed locals beyond declared clobbers.

## Test/Build Signals
Passing output prints `do32: 0xCAFEBABE` and `do16: 0x0000FEBA` in the expected format.
