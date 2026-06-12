# Research: sources/nasm/zlib/inffast.h

## Purpose

`inffast.h` declares the internal fast inflate decoder used by zlib's inflate implementations.

## Important APIs/Data Structures

- `void ZLIB_INTERNAL inflate_fast(z_streamp strm, unsigned start);` exposes the optimized decoder to internal callers.
- `z_streamp` comes from `zlib.h`, while `ZLIB_INTERNAL` is defined by zlib configuration headers to control symbol visibility.

## Control Flow

This header has no runtime control flow. Its declaration enables `inflate.c` and `infback.c` to call `inflate_fast()` once their state machines reach `LEN` mode and have enough input/output space.

## Dependencies

The header assumes callers have already included the zlib type definitions needed for `z_streamp` and visibility macros. In this source set, it is included after `zutil.h`, `inftrees.h`, and `inflate.h` in the C files that use it.

## Integration Points

The declaration is the narrow boundary between the general inflate state machines and the performance-focused decoder in `inffast.c`. It also preserves compatibility with builds that replace the C implementation with assembler through the same symbol.

## Risks

The API does not encode its preconditions in the type signature. Callers must honor the input/output availability and state assumptions documented in `inffast.c`; otherwise the fast loop can read or write beyond valid buffers.

## Test/Build Signals

Compile signals include successful builds of both `inflate.c` and `infback.c` against this declaration, with no prototype mismatch when using C or assembler implementations. Runtime signals come indirectly from inflate tests that enter the fast path.
