# Research: sources/newlib-cygwin/libgloss/bfin/include/cdefBF514.h

## Purpose
This chip header exposes C register pointer macros for the ADSP-BF514 processor, including BF514-specific media-card interface additions.

## Important APIs/Data Structures
It includes `<defBF514.h>`, `<cdef_LPBlackfin.h>`, and `<cdefBF51x_base.h>`. In addition to common BF51x pointers, it defines BF514-specific `pSDH_*` and `pRSI_*` volatile pointer macros for SDH/RSI register blocks.

## Control Flow
There is no runtime flow. The header conditionally wraps macro definitions with MISRA diagnostic suppression.

## Dependencies
It depends on BF514 address constants from `defBF514.h` and common BF51x definitions. The local SDH/RSI macros assume matching address names exist in the definition header.

## Integration Points
Drivers for BF514 SDH/RSI peripherals include this header to access the chip-specific register blocks alongside common BF51x peripherals.

## Risks
The SDH and RSI register blocks overlap conceptually in the same address range, so driver code must target the correct naming convention. Type-width mismatches in register pointer macros can cause bad hardware access.

## Test/Build Signals
Compile tests should reference common BF51x macros plus BF514 `pSDH_*` and `pRSI_*` symbols. Device-level tests should validate SDH/RSI register access widths.
