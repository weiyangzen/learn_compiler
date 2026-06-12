# Research: sources/newlib-cygwin/newlib/libc/stdlib/mprec.c

## Purpose

`mprec.c` implements the multiprecision integer and floating helper routines used by David Gay dtoa/strtod code.

## Important APIs/Data Structures

- Allocation helpers: `Balloc()` and `Bfree()` manage `_Bigint` objects from the reentrancy mprec pool.
- Arithmetic helpers: `multadd`, `s2b`, `i2b`, `mult`, `pow5mult`, `lshift`, `cmp`, and `diff` build and manipulate big integers.
- Floating helpers: `ulp`, `b2d`, `d2b`, `ratio`, `_mprec_log10`, `copybits`, and `any_on` bridge between binary floating values and `_Bigint` words.
- Bit helpers: `hi0bits()` and `lo0bits()` count leading/trailing zero bits in words.

## Control Flow

Big integers are allocated by size class, optionally reused from free lists, and represented by word arrays plus `_wds`/`_maxwds`. Arithmetic routines perform word-wise multiply/add, power-of-five scaling, left shifts, comparisons, and subtraction while growing allocations as needed. Floating conversion helpers extract or assemble exponent/significand information and support dtoa rounding decisions.

## Dependencies

`mprec.h` defines the representation, target floating macros, and prototypes. `_reent` storage supplies per-context allocation pools, and standard headers provide memory/string helpers.

## Integration Points

`gdtoa-gdtoa.c`, `gdtoa-gethex.c`, `gdtoa-hexnan.c`, `ldtoa.c`, and strtod-style code rely on these helpers for exact decimal/binary conversion. Correct allocator behavior is tied to `_REENT_CHECK_MP` and mprec result cleanup.

## Risks

- Word-size and packing macros (`Pack_16`, `Pack_32`, `ULbits`) affect every arithmetic routine.
- Allocation growth paths must preserve values and free old objects correctly.
- Floating bit extraction must match target endian and IEEE/VAX/IBM layout macros.
- Performance can degrade for very long decimal inputs or outputs due to large `_Bigint` operations.

## Test/Build Signals

Tests should include allocator reuse, large decimal strings, powers of five, shifts across word boundaries, comparisons/differences, `d2b`/`b2d` round trips, denormal doubles, and dtoa/strtod round-trip suites across target endian configurations.
