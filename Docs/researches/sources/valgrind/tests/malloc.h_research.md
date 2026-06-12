# Research: sources/valgrind/tests/malloc.h

## Purpose
This test helper header provides portable aligned-allocation helpers for Valgrind tests.

## Important APIs/Data Structures
Defines static unused helper functions `memalign16`, `memalign32`, and `memalign64`, each returning an asserted aligned block. It includes platform-specific malloc headers and `config.h`.

## Control Flow
Each helper allocates with `posix_memalign` on Darwin/FreeBSD or `memalign` elsewhere, asserts allocation success, asserts the expected alignment, and returns the pointer.

## Dependencies
Depends on libc allocation APIs, `<assert.h>`, and Valgrind OS macros `VGO_darwin` and `VGO_freebsd`.

## Integration Points
Included by regression tests that need deterministic 16-, 32-, or 64-byte alignment without repeating platform conditionals.

## Risks
The helpers abort on allocation failure rather than returning errors. Darwin/FreeBSD paths ignore the `posix_memalign` return code except through the pointer assertion.

## Test/Build Signals
Compilation on each supported OS validates header selection; tests using the helpers validate runtime allocation behavior.
