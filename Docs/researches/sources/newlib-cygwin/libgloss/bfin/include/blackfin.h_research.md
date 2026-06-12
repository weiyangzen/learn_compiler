# Research: sources/newlib-cygwin/libgloss/bfin/include/blackfin.h

## Purpose
This is a top-level compatibility include for Blackfin code. It gives users a stable `<blackfin.h>` entry point that forwards to platform-specific definitions.

## Important APIs/Data Structures
The only local macro is the include guard `_BLACKFIN_H`. The effective API is whatever `<sys/platform.h>` selects for the active Blackfin processor.

## Control Flow
There is no runtime control flow. The preprocessor includes `<sys/platform.h>` once.

## Dependencies
It depends entirely on `sys/platform.h`, which is outside this work item but is the selected platform-header dispatcher.

## Integration Points
User and BSP code can include `<blackfin.h>` instead of choosing a more specific chip header directly. Header installation in `Makefile.inc` exposes it as part of the BFIN include set.

## Risks
Because it is only a forwarding header, missing or incorrect platform selection in `sys/platform.h` will make this header appear broken. It does not define processor registers by itself.

## Test/Build Signals
A preprocessing test that includes `<blackfin.h>` for representative `-mcpu` values should confirm the correct downstream platform headers are selected and no duplicate include issues appear.
