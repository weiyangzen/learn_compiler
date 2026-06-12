# Research: sources/nasm/zlib/zutil.h

## Purpose

`zutil.h` is zlib's internal utility and configuration header. It defines common internal types, constants, error helpers, memory macros, tracing hooks, platform defaults, and allocation declarations.

## Important APIs/Data Structures

- Internal aliases include `uch`, `uchf`, `ush`, `ushf`, and `ulg`.
- `z_errmsg`, `ERR_MSG(err)`, and `ERR_RETURN(strm, err)` standardize error reporting.
- Constants include `DEF_WBITS`, `DEF_MEM_LEVEL`, `STORED_BLOCK`, `STATIC_TREES`, `DYN_TREES`, `MIN_MATCH`, `MAX_MATCH`, and `PRESET_DICT`.
- `zmemcpy`, `zmemcmp`, and `zmemzero` map to C library routines or fallback declarations.
- `ZALLOC`, `ZFREE`, and `TRY_FREE` wrap stream allocator callbacks.
- `ZSWAP32()` swaps 32-bit byte order for trailer/header processing.

## Control Flow

The header controls compile-time behavior by selecting target OS codes, file-open macros, memory function availability, debug tracing macros, and default allocation declarations. At runtime, its macros are embedded into callers: error macros set `strm->msg`, allocator macros dispatch through `z_stream`, and tracing macros compile to no-ops unless `ZLIB_DEBUG` is enabled.

## Dependencies

`zutil.h` includes `zlib.h`, and optionally C runtime headers depending on `STDC` and `Z_SOLO`. It relies on configuration from `zconf.h` for type, platform, and feature macros.

## Integration Points

Most implementation files include this header first. It connects public `z_stream` allocator fields to internal allocation, provides block and match constants to deflate/inflate code, and centralizes debug instrumentation used across the library.

## Risks

Because this header is widely included, macro changes can have broad effects. `ERR_RETURN` should only be used after stream validity is known. `ZALLOC` and `ZFREE` assume non-null allocator callbacks, which matters in `Z_SOLO`. OS detection and `F_OPEN` defaults can change gzip behavior on platform-specific builds.

## Test/Build Signals

Signals include clean builds across configured targets, correct no-op/debug tracing behavior, successful allocation through custom `z_stream` callbacks, valid trailer byte swapping, and fallback memory helper linkage when `HAVE_MEMCPY` is disabled.
