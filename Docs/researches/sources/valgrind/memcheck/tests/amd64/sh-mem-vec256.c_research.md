# Research: sources/valgrind/memcheck/tests/amd64/sh-mem-vec256.c

## Purpose
This file instantiates the common shadow-memory vector-copy test for 256-bit AVX transfers.

## Important APIs/Data Structures
It defines `VECTOR_BYTES 32` and `vector_copy(dst, src)` using `vmovupd` through `%ymm7`, with `xmm7` in the clobber list for old GCC compatibility.

## Control Flow
The file supplies the copy primitive and includes `../common/sh-mem-vec128.tmpl.c` for the test body.

## Dependencies
It depends on AVX instruction support and the common vector shadow-memory template.

## Integration Points
Built only under `BUILD_AVX_TESTS` as `sh-mem-vec256`. It tests 32-byte shadow-memory propagation under the same template used for 128-bit copies.

## Risks
The clobber-list workaround is intentional for compiler compatibility. Running without AVX support would fail.

## Test/Build Signals
Expected stderr fixtures for `sh-mem-vec256-plo-*` should match, demonstrating correct 256-bit shadow copy behavior.
