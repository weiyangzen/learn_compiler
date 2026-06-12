# Research: sources/newlib-cygwin/libgloss/bfin/include/cdefBF531.h

## Purpose

`cdefBF531.h` is a compatibility wrapper for ADSP-BF531. Its purpose is to expose the BF532 register pointer map to BF531 code because the header treats BF531 as sharing the BF532-compatible cdef surface.

## Important APIs/Data Structures

The file defines no register pointer macros itself. Its only functional API is `#include <cdefBF532.h>` behind the `_CDEFBF531_H` include guard. All actual `p...` macros, helper pointer typedef-style macros, and included core definitions come from `cdefBF532.h`.

## Control Flow

There is no runtime flow and only minimal preprocessing flow: guard against repeated inclusion, include `cdefBF532.h`, and close the guard.

## Dependencies

The wrapper depends directly on `cdefBF532.h`. It therefore inherits that header's dependencies on `defBF532.h`, `cdef_LPBlackfin.h`, `ccblkfn.h`, and BF532-compatible address macros.

## Integration Points

Code that is written to include a BF531-specific header can use this file without needing to know that the actual register pointer definitions are provided by the BF532 header. This keeps chip-selection include paths stable while sharing the same MMR pointer map.

## Risks

Because the wrapper includes BF532 definitions, any BF531/BF532 register-map difference not represented by `cdefBF532.h` would be invisible at compile time. Include diagnostics from `cdefBF532.h` may mention 532-compatible chips rather than BF531 specifically. The wrapper does not include `defBF531.h`, so it is only correct if BF531 truly uses the BF532 cdef map in this source tree.

## Test/Build Signals

A simple preprocess or compile check should include `cdefBF531.h` and reference a few macros that are actually defined by `cdefBF532.h`, such as `pPLL_CTL`, `pUART_THR`, `pDMA0_CONFIG`, and `pPPI_CONTROL`. The main failure signals are missing transitive BF532 dependencies or unexpected target-compatibility warnings.
