# Research: sources/newlib-cygwin/newlib/libc/stdlib/gdtoaimp.h

## Purpose

`gdtoaimp.h` is the private implementation header that maps David Gay dtoa internals onto newlib's mprec and reentrancy infrastructure.

## Important APIs/Data Structures

- Macro remaps such as `dtoa`, `gdtoa`, `freedtoa`, `dtoa_result`, `nrv_alloc`, `quorem`, `rshift`, `rv_alloc`, and `trailz` hide or redirect internal symbols.
- `MULTIPLE_THREADS` controls whether dtoa result storage is per-reentrancy object rather than a single global.
- The header includes `mprec.h` and `gdtoa.h`, making `_Bigint`, `FPI`, rounding constants, and result flags available together.

## Control Flow

This header has no runtime flow. Its preprocessor flow selects symbol names, result-storage strategy, and helper visibility before the implementation files are compiled.

## Dependencies

`mprec.h` supplies big-integer and floating bit macros; `gdtoa.h` supplies the conversion API. Newlib configuration macros decide whether the private remaps are active.

## Integration Points

Every `_USE_GDTOA` implementation file includes this header to share symbol naming and allocator conventions. It is the integration point that lets imported gdtoa code coexist with other newlib dtoa and strtod objects without public symbol collisions.

## Risks

- Incorrect symbol remapping can produce duplicate symbols or accidentally expose internal helpers.
- Threaded and non-threaded result-storage modes have different lifetime rules.
- Because the header changes names with macros, debugging and stack traces can be harder to connect to source identifiers.

## Test/Build Signals

Builds with and without `MULTIPLE_THREADS`, `_REENT_ONLY`, and `_USE_GDTOA` should compile cleanly. Link checks should ensure only intended public conversion symbols are exported.
