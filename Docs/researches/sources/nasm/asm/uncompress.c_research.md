# Research: sources/nasm/asm/uncompress.c

## Purpose
Decompresses compressed standard macro data using zlib while avoiding header conflicts by isolating zlib usage in this source file.

## Important APIs/data structures
Exports `uncompress_stdmac(macros_t *sm)`. Internal callbacks `nasm_z_alloc` and `nasm_z_free` route zlib allocations through NASM allocation wrappers. Uses zlib `z_stream`.

## Control flow
Allocates a destination buffer of `sm->dsize`, initializes a zeroed zlib stream over `sm->zdata`, calls `inflateInit2`, inflates to `Z_FINISH`, panics on failure, ends the stream, and returns the decompressed buffer.

## Dependencies
Includes `zlib.h`, `macros.h`, `nasmlib.h`, and `error.h`; the file comment notes separation from `opflags.h` conflicts.

## Integration points
Used by standard macro loading code that stores compressed macro payloads in generated or embedded `macros_t` structures.

## Risks
Assumes compressed metadata sizes are correct and treats decompression failure as an internal panic. Callers own the returned allocated buffer.

## Test/build signals
Build requires zlib or NASM's configured zlib fallback. Tests should validate decompression of known standard macro blobs and failure behavior for corrupt metadata in diagnostic builds.
