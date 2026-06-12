# Research: sources/newlib-cygwin/libgloss/m68k/atari/atari-traps.h

## Purpose

Declares the limited GEMDOS/XBIOS trap wrapper surface used by Atari libgloss.

## Important APIs and Data Structures

Declares `trap1_e`, `trap1_19`, `trap1_2a`, `trap1_2b`, `trap1_2c`, `trap1_2d`, `trap1_2f`, path/file traps from `trap1_39` through `trap1_56`, `trap14_11`, and `trap14_26`. Defines special handles `GSH_*` and Pexec mode constants `PE_*`.

## Control Flow

As a header, control flow is provided by `atari-traps.c`; callers select a typed wrapper matching the GEMDOS/XBIOS function they need.

## Dependencies

Depends on `atari-gem_basepage.h` for `struct DTA` and on Atari trap numbering conventions. The C++ guard enables use from C++ runtime code.

## Integration Points

This header is the ABI contract between syscall wrappers and the inline assembly trap implementation.

## Risks

Only trap calls used by the current libgloss are declared. Adding wrappers without matching stack argument order in `atari-traps.c` would be unsafe.

## Test and Build Signals

Build signals are clean prototypes for all Atari syscall files and no implicit declaration warnings for trap wrappers.
