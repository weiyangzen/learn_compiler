# Research: sources/valgrind/memcheck/tests/amd64/insn-pcmpistri.c

## Purpose
This test exercises SSE4.2 `pcmpistri` in an aligned `strlen` implementation and checks that undefinedness only matters up to the terminating null byte.

## Important APIs/Data Structures
Functions include `aligned_strlen`, `test_strlen`, and `doit`. The test uses aligned allocations, `VALGRIND_SET_VBITS`, and inline `movdqa`/`pcmpistri`.

## Control Flow
`test_strlen` copies a string into a 16-byte-aligned rounded buffer. For valid cases, bytes after the null are marked undefined; for invalid cases, the null byte is marked undefined. `aligned_strlen` scans in 16-byte chunks with `pcmpistri`, and `doit` prints normal and diagnostic-triggering results across many lengths.

## Dependencies
It depends on `_XOPEN_SOURCE 600`, `posix_memalign`, SSE4.2 assembler support, and Memcheck client requests.

## Integration Points
Conditionally built by `amd64/Makefile.am` when `HAVE_ASM_CONSTRAINT_P` is available. It has expected stdout and stderr fixtures.

## Risks
The instruction requires CPU/tool support and precise inline assembly constraints. The test assumes 16-byte alignment and that `pcmpistri` memory accesses do not over-report undefined bytes after the string terminator.

## Test/Build Signals
Expected stdout prints correct lengths for defined cases; stderr captures expected warnings when the null byte itself is undefined.
