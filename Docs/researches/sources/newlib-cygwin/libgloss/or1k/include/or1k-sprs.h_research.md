# Research: sources/newlib-cygwin/libgloss/or1k/include/or1k-sprs.h

## Purpose
Provides generated OR1K special-purpose register addresses, masks, and bitfield helpers.

## Important APIs/Data Structures
Defines register groups and hundreds of `*_ADDR`, `*_MASK`, `*_GET`, and `*_SET` macros for system, MMU, cache, debug, performance, power, PIC, tick timer, and FPU-related SPRs. Uses `OR1K_UNSIGNED` to make constants assembler/C compatible.

## Control Flow
There is no runtime control flow; clients use macros to compose SPR addresses and manipulate bitfields before calling `or1k_mfspr`, `or1k_mtspr`, or assembly `l.mfspr`/`l.mtspr`.

## Dependencies
Depends on whether `__ASSEMBLER__` is defined to choose literal suffix handling.

## Integration Points
Used throughout OR1K cache, MMU, interrupt, timer, startup, and support code as the register authority.

## Risks
The file is generated from a fixed revision; manual edits or stale generated content can desynchronize code from hardware. Macro misuse can silently set the wrong bitfield.

## Test/Build Signals
Compile C and assembly users to ensure macros are valid in both contexts. Runtime smoke should exercise representative SR, PIC, cache, and tick-timer fields.
