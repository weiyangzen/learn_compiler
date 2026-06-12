# Research: sources/valgrind/memcheck/tests/amd64/sh-mem-vec128.c

## Purpose
This file instantiates a common 128-bit shadow-memory vector-copy test for amd64 using SSE loads and stores.

## Important APIs/Data Structures
It defines `VECTOR_BYTES 16` and a noinline `vector_copy(dst, src)` that executes `movups (%src), %xmm7` followed by `movups %xmm7, (%dst)`.

## Control Flow
After defining the architecture-specific copy primitive, the file includes `../common/sh-mem-vec128.tmpl.c`, which supplies the actual test body.

## Dependencies
It depends on SSE inline assembly and the common template file. The template is outside this work item but is the consumer of `VECTOR_BYTES` and `vector_copy`.

## Integration Points
Built by `amd64/Makefile.am` as `sh-mem-vec128`. It checks Memcheck shadow-memory behavior for vector-width copies under partial-load options.

## Risks
The source is only a specialization layer; changing the function signature or macro name breaks the template. The test assumes unaligned `movups` is the desired copy instruction.

## Test/Build Signals
Expected stderr is provided by `sh-mem-vec128-plo-*` fixtures. Passing output indicates the template observed correct 16-byte shadow transfer.
