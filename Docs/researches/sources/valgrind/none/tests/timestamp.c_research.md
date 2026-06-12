# Research: sources/valgrind/none/tests/timestamp.c

## Purpose
Creates two use-after-free reads separated by a sleep so Valgrind diagnostics can show distinct temporal or timestamp behavior.

## Important APIs/Data Structures
`calloc`, `free`, `sleep`, and indexed pointer reads after free are the relevant APIs.

## Control Flow
`main` allocates an int, frees it, reads `x[0]`, sleeps one second, reads `x[0]` again, and returns the accumulated value.

## Dependencies
Depends on malloc/free interception and scheduler time passage.

## Integration Points
Integrates with Memcheck-style diagnostics even though it lives in none tests, likely to exercise timestamped error reporting plumbing.

## Risks
The program intentionally has undefined behavior. Native execution result is meaningless; Valgrind diagnostic stability is the real signal.

## Test/Build Signals
Expected harness output should include two invalid reads with time separation semantics if enabled.
