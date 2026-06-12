# Research: sources/valgrind/memcheck/tests/amd64-linux/access_below_sp.c

## Purpose
amd64 Linux test for Memcheck behavior when reading below the current stack pointer after making that memory safely mapped.

## Important APIs/Data Structures
Defines `COMPILER_BARRIER`, `make_below_sp_safe`, and `main`. Uses a 15000-byte stack array, a checksum loop, and inline assembly `movl -8192(%rsp), %reg`.

## Control Flow
The helper touches a large stack buffer to fault in stack pages below SP, computes and prints a checksum to keep the work live, then main reads 8192 bytes below `%rsp` and prints the value.

## Dependencies
Depends on Linux stack growth behavior, amd64 `%rsp`, GCC inline assembly, and stdio.

## Integration Points
Built as `access_below_sp`; two `.vgtest` entries in the Makefile exercise expected behavior variants.

## Risks
Stack probing assumptions can vary with guard pages, compiler optimization, or ABI changes. The test intentionally reads outside normal stack-frame bounds.

## Test/Build Signals
Passing signal is expected stderr output and no process crash after the below-SP mapping preparation.
