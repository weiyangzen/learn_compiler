# Research: sources/newlib-cygwin/newlib/libc/machine/xtensa/include/xtensa/config/core-isa.h

## Purpose

`sources/newlib-cygwin/newlib/libc/machine/xtensa/include/xtensa/config/core-isa.h` provides minimum Xtensa core-configuration macros for building newlib/libm/libgloss when vendor HAL headers are absent.

## Important APIs and Data Structures

- Important macros: `XCHAL_HAVE_BE`, `XCHAL_HAVE_DENSITY`, `XCHAL_HAVE_DFP`, `XCHAL_HAVE_FP`, `XCHAL_HAVE_FP_SQRT`, `XCHAL_HAVE_L32R`, `XCHAL_HAVE_LOOPS`, `XCHAL_HAVE_WINDOWED`, `XCHAL_INST_FETCH_WIDTH`, `XCHAL_NUM_AREGS`, `_XTENSA_CORE_CONFIGURATION_H`.
- Direct includes: `xtensa/config/core-isa.h`.
- The public surface is a set of `XCHAL_*` core-configuration macros derived from compiler predefined `__XCHAL_*` values or defaults.

## Control Flow

When building libc/libm/libgloss, the header maps optional compiler-provided `__XCHAL_*` values to public `XCHAL_*` macros with defaults; outside those builds it defers to the next Xtensa HAL header.

## Dependencies

The file depends on direct includes `xtensa/config/core-isa.h`; Xtensa ABI, optional register windows, and `xtensa-asm.h` assembler helpers.

## Integration Points

This file contributes to the Xtensa machine libc support and is consumed by the machine build or assembly sources.

## Risks

Xtensa variants depend on ABI configuration macros; register-window and call0 paths must not be mixed incorrectly.

## Test and Build Signals

Source size signal: 115 lines. header consumers should compile under C and C++ where guarded and validate ABI constants against target headers; Xtensa builds should assemble under windowed/call0-relevant configurations and run string/memory ABI tests.
