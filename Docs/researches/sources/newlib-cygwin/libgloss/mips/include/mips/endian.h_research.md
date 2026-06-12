# Research: sources/newlib-cygwin/libgloss/mips/include/mips/endian.h

## Purpose
Provides MIPS-specific byte-order definitions for code that includes it through `machine/endian.h`. It selects `_BYTE_ORDER` from compiler-provided MIPS endian macros and exposes optimized byte-swap helpers when the ISA supports them.

## Important APIs/Data Structures
Defines `_LITTLE_ENDIAN`, `_BIG_ENDIAN`, and `_BYTE_ORDER`. For MIPS ISA revision 2 or newer outside MIPS16 mode, it defines `MD_SWAP`, `__swap16md(x)`, and `__swap32md(x)` using `wsbh` and `rotr` inline assembly.

## Control Flow
This is preprocessor-controlled: it rejects direct inclusion unless `__MACHINE_ENDIAN_H__` is already defined, then chooses big or little endian based on `__MIPSEB__`, `MIPSEB`, `__MIPSEL__`, or `MIPSEL`. The optimized swap macros are compiled only for C/C++ and supported ISA modes.

## Dependencies
Depends on `<stdint.h>` and `<sys/types.h>` for non-assembler use, and on compiler definitions for ISA revision, MIPS16 mode, and target endian.

## Integration Points
Feeds `<sys/endian.h>` through `MD_SWAP`, allowing libc code to use MIPS-native swap sequences. It is part of the machine header path rather than a standalone public include.

## Risks
Direct include fails intentionally. Builds with incomplete target macros fail at `_BYTE_ORDER`. The inline assembly assumes `wsbh`/`rotr` are valid for the selected compiler ISA revision.

## Test/Build Signals
Useful checks are preprocessing under `-EB` and `-EL`, compiling callers that use `__swap16md` and `__swap32md`, and confirming no direct include bypasses `machine/endian.h`.
