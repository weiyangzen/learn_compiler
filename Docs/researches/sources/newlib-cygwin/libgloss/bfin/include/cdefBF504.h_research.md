# Research: sources/newlib-cygwin/libgloss/bfin/include/cdefBF504.h

## Purpose
This chip header exposes C register pointer macros for the ADSP-BF504 processor.

## Important APIs/Data Structures
It defines the `_CDEF_BF504_H` guard and includes the LP Blackfin core register definitions plus the BF50x common peripheral register pointer set. It adds no BF504-specific pointer macros of its own.

## Control Flow
There is no runtime flow. The preprocessor includes `<cdef_LPBlackfin.h>` and `<cdefBF50x_base.h>`.

## Dependencies
It depends on core register pointer definitions and the BF50x base C definitions. Address constants come from the base definition headers included by that chain.

## Integration Points
Code targeting BF504 can include this file to access `p*` volatile MMR pointer macros for common BF50x peripherals. It is installed through the BFIN header installation rules.

## Risks
The file assumes BF504 has no extra C definitions beyond the BF50x base set. If a device-specific peripheral is needed, it must be added here or in the base headers without breaking other BF50x parts.

## Test/Build Signals
Preprocessor tests should include this header for BF504 builds and reference representative common macros such as PLL, SIC, UART, SPI, timer, DMA, and GPIO pointers.
