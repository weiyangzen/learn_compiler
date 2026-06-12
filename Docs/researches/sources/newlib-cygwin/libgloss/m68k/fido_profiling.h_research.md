# Research: sources/newlib-cygwin/libgloss/m68k/fido_profiling.h

## Purpose

Declares Fido profiling control hooks expected by profiling-enabled runtime code.

## Important APIs and Data Structures

Declares `monconfig(unsigned char *, unsigned)`, `moncontrol(int)`, and `_mcleanup(void)` under include guard `FIDO_PROFILING_H`.

## Control Flow

The header has no runtime flow; clients include it to call monitor/profiling setup, control, and cleanup routines.

## Dependencies

Depends on separate profiling implementations providing the declared symbols.

## Integration Points

Serves as the public contract for Fido profiling support beside the BSP runtime.

## Risks

Including this header without linking profiling support leaves unresolved symbols. It does not describe buffer ownership beyond the prototype.

## Test and Build Signals

Signals include clean compilation of profiling clients and successful link/run when the profiling implementation is present.
