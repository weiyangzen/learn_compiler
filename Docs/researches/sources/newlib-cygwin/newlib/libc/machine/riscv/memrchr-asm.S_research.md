# Research: sources/newlib-cygwin/newlib/libc/machine/riscv/memrchr-asm.S

## Purpose
Implements vectorized reverse byte search for RISC-V `memrchr`.

## Important APIs/Data Structures
Exports `memrchr`; uses vector compare masks, `vfirst.m`, `vid.v`, and `vredmaxu.vs` to find the highest matching lane in each reverse chunk.

## Control Flow
Starts at `src + length`, scans chunks backward, returns the highest-addressed match in the current chunk, or NULL when all chunks are exhausted.

## Dependencies
Depends on vector ISA and fast-build feature guards.

## Integration Points
Paired with `memrchr.c`, the scalar C fallback.

## Risks
Risks include reverse chunk pointer arithmetic, selecting the last match rather than first mask lane, and zero-length handling.

## Test/Build Signals
Tests should cover multiple matches in one chunk, match at start/end, no match, and unaligned buffers.
