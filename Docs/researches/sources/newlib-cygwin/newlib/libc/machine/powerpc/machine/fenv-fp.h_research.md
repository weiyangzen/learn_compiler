# Research: sources/newlib-cygwin/newlib/libc/machine/powerpc/machine/fenv-fp.h

## Purpose

`fenv-fp.h` implements PowerPC hard-float `<fenv.h>` operations using the FPSCR register.

## Important APIs and Data Structures

The APIs are inline standard fenv functions plus BSD-visible `feenableexcept`, `fedisableexcept`, and `fegetexcept`. The central data structure is `union __fpscr`, manipulated through `__mffs` and `__mtfsf`; constants include `FE_INVALID`, `FE_ALL_INVALID`, `FE_VXSOFT`, `_ROUND_MASK`, `_ENABLE_MASK`, and `_FPUSW_SHIFT`.

## Control Flow

Each operation reads FPSCR, masks or sets exception, enable, or rounding bits, and writes FPSCR back when needed. `feholdexcept` saves the environment and clears exceptions/enables; `feupdateenv` merges saved environment with currently raised exceptions.

## Dependencies

It depends on the including PowerPC fenv header for `union __fpscr`, constants, and inline FPSCR access helpers. It also depends on hard-float code generation being valid for the target.

## Integration Points

This header is the PowerPC hardware-backed implementation behind public fenv APIs.

## Risks

Invalid exception handling is subtle because `FE_INVALID` expands to multiple VX bits for clear/set operations. Exception-enable bit shifts are opposite between software masks and FPSCR positions, so helper macros must stay synchronized.

## Test and Build Signals

Build signals are successful hard-float compilation and no inclusion in soft-float-only multilibs. Runtime tests should set each rounding mode, raise/clear/test exceptions, save/restore environments, and check BSD exception masks.
