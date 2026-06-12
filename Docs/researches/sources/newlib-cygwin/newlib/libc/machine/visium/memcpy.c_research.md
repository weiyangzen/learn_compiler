# Research: sources/newlib-cygwin/newlib/libc/machine/visium/memcpy.c

## Purpose

`sources/newlib-cygwin/newlib/libc/machine/visium/memcpy.c` implements the Visium-optimized `memcpy` routine used by the machine string/memory library.

## Important APIs and Data Structures

- Primary public symbols or entry points: `memcpy`.
- Important macros: `INST_BARRIER`, `MOVE_10_OBJECTS`, `MOVE_11_OBJECTS`, `MOVE_12_OBJECTS`, `MOVE_16_OBJECTS`, `MOVE_1_OBJECT`, `MOVE_2_OBJECTS`, `MOVE_32_OBJECTS`, `MOVE_3_OBJECTS`, `MOVE_4_OBJECTS`, `MOVE_5_OBJECTS`, `MOVE_6_OBJECTS`.
- Direct includes: `../../string/local.h`, `memcpy.h`, `stddef.h`.

## Control Flow

`memcpy` aligns source and destination where profitable, expands block moves through large unrolled macros, uses memory barriers around inline assembly-sensitive regions, and finishes with smaller tails before returning the original destination.

## Dependencies

The file depends on direct includes `../../string/local.h`, `memcpy.h`, `stddef.h`; Visium ABI assumptions plus local machine helper headers.

## Integration Points

This file plugs into Visium's machine string/memory library and is selected by the Visium `Makefile.inc` fragment.

## Risks

The optimized memory routines rely on alignment-sensitive unrolled operations and must remain synchronized with the noted libgcc counterparts where comments require it.

## Test and Build Signals

Source size signal: 879 lines. memory tests should cover overlap for `memmove`, alignment offsets, zero lengths, and large unrolled block sizes.
