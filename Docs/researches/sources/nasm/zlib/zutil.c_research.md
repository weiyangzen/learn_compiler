# Research: sources/nasm/zlib/zutil.c

## Purpose

`zutil.c` implements shared utility functions for zlib: version reporting, compile-flag reporting, error-string lookup, optional memory routines, and default allocation/free hooks for non-`Z_SOLO` builds.

## Important APIs/Data Structures

- `z_errmsg[10]` maps zlib return codes to static messages.
- `zlibVersion()` returns `ZLIB_VERSION`.
- `zlibCompileFlags()` encodes type sizes and compile-time options in a `uLong` bitfield.
- `zError()` exposes error-code-to-string conversion.
- `zmemcpy()`, `zmemcmp()`, and `zmemzero()` are fallback memory helpers when `HAVE_MEMCPY` is not available.
- `zcalloc()` and `zcfree()` provide default allocators when `Z_SOLO` is not defined.

## Control Flow

`zlibCompileFlags()` builds a bitfield by switching on the sizes of `uInt`, `uLong`, `voidpf`, and `z_off_t`, then conditionally setting bits for debug, calling convention, fixed-table generation, CRC table mode, gzip omissions, PKZIP compatibility, fastest deflate, and printf-family capabilities.

The memory helper section is conditional. Without `HAVE_MEMCPY`, simple byte loops implement copy, compare, and zero. Without `Z_SOLO`, allocator implementations select special 16-bit system paths when configured, otherwise call `malloc()` or `calloc()` and `free()`.

## Dependencies

The file includes `zutil.h` and, when not `Z_SOLO`, `gzguts.h`. It depends on configuration macros from `zconf.h` and optional C runtime allocation/memory functions.

## Integration Points

`inflate.c`, `infback.c`, and other zlib implementation files use `ERR_MSG`, `zmemcpy`, `ZALLOC`, and `ZFREE` contracts provided by `zutil.h` and implemented here when needed. Public callers can use `zlibVersion()`, `zlibCompileFlags()`, and `zError()`.

## Risks

`zlibCompileFlags()` must stay synchronized with `zlib.h` documentation. In `Z_SOLO` builds, default `zcalloc()`/`zcfree()` are not provided, which changes initialization behavior. The default allocator multiplies `items * size` without an explicit overflow check in the normal path, so callers must pass bounded internal sizes. Legacy 16-bit allocator paths are fragile and platform-specific.

## Test/Build Signals

Signals include expected version string, compile flags matching the build configuration, correct messages from `zError()`, fallback memory routine tests under `NO_MEMCPY`, allocator/free behavior in non-`Z_SOLO` builds, and successful inflate initialization only with explicit allocators in `Z_SOLO` builds.
