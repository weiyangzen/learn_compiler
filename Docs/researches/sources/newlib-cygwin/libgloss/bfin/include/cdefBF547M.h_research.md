# Research: sources/newlib-cygwin/libgloss/bfin/include/cdefBF547M.h

## Purpose

`cdefBF547M.h` is a BF547M compatibility wrapper. It maps BF547M includes to the BF547 C definition header because this repository does not model separate BF547M register differences here.

## Important APIs and Data Structures

- Include guard `_CDEF_BF547M_H` protects the wrapper.
- The only functional content is `#include <cdefBF547.h>`.
- It declares no independent register pointers, structures, or macros beyond the include guard.

## Control Flow

There is no runtime control flow. The preprocessor enters the guard and delegates to `cdefBF547.h`, where the actual register pointer macros are defined.

## Dependencies

The wrapper depends on `cdefBF547.h` and its transitive dependencies: `defBF547.h`, `cdef_LPBlackfin.h`, and `cdefBF54x_base.h`. Any BF547M register access behavior is inherited from the BF547 header.

## Integration Points

`sys/_adi_platform.h` includes this file for BF547M target selections. This keeps target selection explicit while reusing the BF547 register pointer surface for BF547M builds.

## Risks

If BF547M has register-level differences from BF547, this alias would compile code against the wrong definitions until the wrapper grows variant-specific changes. Audits must treat this file as an alias, not as evidence of an independently reviewed BF547M map.

## Test and Build Signals

The useful signal is that BF547M-targeted preprocessing through `sys/_adi_platform.h` exposes the same macros as `cdefBF547.h`. A compile check should include `cdefBF547M.h` and type-check representative BF547-specific blocks such as SPORT0, EPPI0, UART2, ATAPI, SDH, USB, keypad, and PIXC.
