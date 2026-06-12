# Research: sources/nasm/zlib/zlib.h

## Purpose

`zlib.h` is the public API contract for zlib 1.3.1. It defines stream structures, constants, compression/decompression entry points, checksum APIs, gzip file APIs when enabled, initialization macros, and selected undocumented/internal diagnostics.

## Important APIs/Data Structures

- `z_stream` is the central streaming state passed to deflate and inflate APIs.
- `gz_header` carries gzip header metadata for `deflateSetHeader()` and `inflateGetHeader()`.
- Return codes include `Z_OK`, `Z_STREAM_END`, `Z_NEED_DICT`, `Z_STREAM_ERROR`, `Z_DATA_ERROR`, `Z_MEM_ERROR`, `Z_BUF_ERROR`, and `Z_VERSION_ERROR`.
- Basic APIs include `deflateInit()`, `deflate()`, `deflateEnd()`, `inflateInit()`, `inflate()`, and `inflateEnd()`.
- Advanced inflate APIs include `inflateInit2()`, `inflateSetDictionary()`, `inflateSync()`, `inflateCopy()`, `inflatePrime()`, `inflateMark()`, `inflateGetHeader()`, and the `inflateBack*()` callback interface.
- Checksum APIs include `adler32*()` and `crc32*()`.

## Control Flow

The header has no runtime implementation but defines caller-visible API flow. Users initialize `z_stream`, call an init macro that injects `ZLIB_VERSION` and `sizeof(z_stream)`, repeatedly call `deflate()` or `inflate()` while managing `next_in`/`avail_in` and `next_out`/`avail_out`, then call the matching end function. Advanced flows support raw/gzip modes through `windowBits`, preset dictionaries, block-boundary returns, state copying, recovery sync, gzip metadata, and callback-based raw inflate.

## Dependencies

`zlib.h` includes `zconf.h` for platform types, export macros, and feature gates. In this NASM copy, `Z_SOLO` from `zconf.h` excludes most utility compression helpers and `gz*` file APIs from public declaration while retaining core stream and checksum APIs.

## Integration Points

All zlib implementation files and consumers include this header. `inflate.c`, `infback.c`, `zutil.c`, and table code implement declarations from this contract. The initialization macros are the integration point that protects ABI compatibility between headers and object code.

## Risks

Applications must not mutate internal fields or assume `state` layout. Mismatched headers and libraries are caught only by major version and `z_stream` size checks. `Z_SOLO` changes available APIs and allocator expectations compared with full zlib. `gzgetc()` is a macro over exposed internal fields when gzip APIs are enabled, so `gzFile` layout compatibility matters.

## Test/Build Signals

Signals include public-header compilation from C and C++, ABI version checks through init macros, stream round trips for deflate/inflate, raw/zlib/gzip wrapper behavior, checksum correctness, `Z_SOLO` builds excluding unavailable APIs, and `zlibCompileFlags()` matching configured type sizes and options.
