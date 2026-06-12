# Research: sources/valgrind/memcheck/tests/x86/sh-mem-vec128.c

## Purpose
This file instantiates a common 128-bit shadow-memory vector-copy test for x86 SSE.

## Important APIs and Data Structures
It defines `VECTOR_BYTES 16` and a noinline `vector_copy(void *dst, void *src)` that performs `movups` load/store through `%xmm7`. It then includes `../common/sh-mem-vec128.tmpl.c`, which provides the actual test body.

## Control Flow
Runtime flow is mostly in the included template. The local `vector_copy` supplies the architecture-specific operation that copies 16 bytes of data and shadow state.

## Dependencies
It depends on SSE `movups`, x86 inline assembly, and the shared template file.

## Integration Points
The x86 Makefile runs this test in configurations that compare partial-loads-ok behavior (`plo-no` and `plo-yes`) through separate `.vgtest` and expected stderr files.

## Risks
Because most logic is in the template, local changes can silently alter template assumptions. SSE support and correct clobber declarations are required.

## Test/Build Signals
Passing behavior is determined by the template-generated Memcheck diagnostics matching the `sh-mem-vec128` expected stderr files.
