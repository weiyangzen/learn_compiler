# Research: sources/valgrind/none/tests/stackgrowth.c

## Purpose
Forces ordinary stack growth through deep recursion to ensure Valgrind handles expanding stack segments.

## Important APIs/Data Structures
`memset`, recursive `test`, and constants `DEPTH` and `FRAME` are the important local constructs.

## Control Flow
`main` calls `test(4096)`. Each recursive frame allocates a 1024-byte volatile-ish local buffer, fills it, recurses until depth 1, then returns and prints `PASSED`.

## Dependencies
Depends on sufficient stack allowance and compiler preserving stack frames because the buffer is touched.

## Integration Points
Integrates with Valgrind stack growth detection and signal-based stack extension paths.

## Risks
Native stack limits or aggressive optimization could change depth behavior. The test intentionally consumes several megabytes of stack.

## Test/Build Signals
Expected output is `PASSED` and exit 0.
