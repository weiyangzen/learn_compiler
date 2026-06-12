# Research: sources/newlib-cygwin/include/md5.h

## Purpose

`md5.h` declares the GNU MD5 digest interface and context structure. It supports incremental hashing, whole-buffer hashing, and stream hashing while handling host portability for 32-bit integer and pointer-width typedefs.

## Important APIs/Data Structures

`md5_uint32` is selected through `_LIBC`, `<stdint.h>`, `<sys/types.h>`, or limits-based fallback logic, and `md5_uintptr` tracks a pointer-sized unsigned type. `struct md5_ctx` stores state words `A`, `B`, `C`, `D`, total byte counters, buffered length, and an aligned 128-byte buffer. The public functions are `md5_init_ctx`, `md5_process_block`, `md5_process_bytes`, `md5_finish_ctx`, `md5_read_ctx`, `md5_stream`, and `md5_buffer`.

## Control Flow

Callers initialize a context, feed full blocks through `md5_process_block` or arbitrary bytes through `md5_process_bytes`, then use `md5_finish_ctx` to finalize padding and produce the 16-byte little-endian digest. `md5_read_ctx` reads the current digest state without finalizing, while `md5_stream` and `md5_buffer` wrap the incremental sequence for common inputs.

## Dependencies

The header includes `<stdio.h>` for `FILE`, `ansidecl.h` for attributes, and optional integer/type headers. It depends on `size_t` being available and uses `ATTRIBUTE_ALIGNED_ALIGNOF(md5_uint32)` to align the internal buffer. Implementations must provide the declared functions.

## Integration Points

This interface is used by tools that need MD5 checksums for files, buffers, or protocol/object metadata. The `extern "C"` guard makes it usable from C++ toolchain code.

## Risks

`md5_process_block` requires `len` to be a multiple of 64, unlike `md5_process_bytes`; mixing them incorrectly can corrupt a digest. Result buffers for `md5_finish_ctx` and `md5_read_ctx` may need 32-bit alignment on some systems. The fallback 32-bit type detection deliberately triggers a compile error if it cannot identify a suitable type.

## Test/Build Signals

Build signals include resolving `md5_uint32` correctly on libc, stdint, and fallback configurations. Runtime signals include matching known MD5 test vectors, identical results between incremental and `md5_buffer` paths, successful stream hashing, little-endian digest byte order, and correct handling of inputs around 64-byte block boundaries.
