# Research: sources/nasm/nasmlib/fileio.c

## Purpose
Provides fatal read/write wrappers and little-endian integer output helpers for NASM object writers.

## Important APIs/Data Structures
Exports `nasm_read`, `nasm_write`, `fwriteint16_t`, `fwriteint32_t`, `fwriteint64_t`, `fwriteaddr`, and `fwritezero`.

## Control Flow
Read/write wrappers call `fread`/`fwrite` and fatal on errors or short transfers. Integer helpers convert values to little-endian before writing. `fwritezero` attempts file truncation extension for large zero runs, then writes from `zero_buffer` for any remainder.

## Dependencies
Depends on `compiler.h`, `nasmlib.h`, `error.h`, endian helpers, `zero_buffer`, and platform truncation APIs such as `ftruncate` or `_chsize`.

## Integration Points
Used by output backends to serialize object headers, relocations, section contents, padding, and reserved zero space.

## Risks
`fwriteaddr` writes the low `size` bytes of a little-endian 64-bit value; callers must validate supported sizes. Sparse/truncated zero extension behavior varies by filesystem and platform.

## Test/Build Signals
Binary golden tests should verify exact little-endian byte output and zero-fill lengths. Error-path tests need simulated short reads/writes.
