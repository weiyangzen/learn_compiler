# Research: sources/nasm/zlib/zconf.h

## Purpose

`zconf.h` configures zlib's public types, symbol visibility, platform compatibility, and optional symbol prefixing. This NASM copy also applies local configuration choices for a standalone embedded build.

## Important APIs/Data Structures

- `Z_SOLO` is defined, disabling parts of zlib that depend on the full C/POSIX environment.
- `z_off_t` and `z_off64_t` are mapped to `off_t`.
- `Byte`, `Bytef`, `uInt`, `uLong`, `z_size_t`, `voidp`, `voidpf`, `voidpc`, and `z_crc_t` are defined here.
- `ZEXTERN`, `ZEXPORT`, `ZEXPORTVA`, and `FAR` define external linkage, calling convention, and pointer annotation.
- `MAX_WBITS` and `MAX_MEM_LEVEL` set default compression/decompression resource bounds.
- `Z_PREFIX` support renames exported zlib symbols and typedefs.

## Control Flow

The header is compile-time control flow. It first includes NASM's `compiler.h`, enables `HAVE_VSNPRINTF`, sets `Z_SOLO`, and maps offset types. It then optionally rewrites symbols under `Z_PREFIX`, detects target platforms and 16-bit memory models, infers ANSI C support, defines size and pointer types, sets export macros for Windows or other targets, and finally disables upstream large-file include logic under a `NASM hack` block.

## Dependencies

The file depends on `compiler.h` from the NASM source tree and on platform compiler predefined macros. Since upstream include logic for `unistd.h`, `stdarg.h`, and related large-file detection is disabled, the build must provide compatible `off_t` and any needed declarations through NASM's environment.

## Integration Points

Every public and internal zlib header includes `zconf.h` through `zlib.h`. Its `Z_SOLO` definition changes behavior in `inflate.c`, `infback.c`, `zutil.c`, and public API exposure in `zlib.h`. Symbol prefixing affects link compatibility when zlib is embedded alongside another zlib copy.

## Risks

Local NASM changes mean this is not a stock upstream `zconf.h`. `Z_SOLO` removes default allocator fallback in inflate initialization, so callers must initialize `zalloc` and `zfree`. Disabling upstream large-file setup can break builds if `off_t` is not already defined. Symbol-prefix macros must remain complete to avoid collisions in embedded builds.

## Test/Build Signals

Signals include compiling NASM's embedded zlib on target platforms, verifying `sizeof` assumptions reported by `zlibCompileFlags()`, checking that no duplicate zlib symbols appear when linked with external zlib, and testing inflate initialization with explicit allocators under `Z_SOLO`.
