# Research: sources/newlib-cygwin/libgloss/mips/lsipmon.S

## Purpose
Builds the PMON monitor interface variant for LSI targets.

## Important APIs/Data Structures
Defines `LSI` and includes `pmon.S`; all exported APIs come from the included PMON file, including monitor syscall shims and memory-info helpers.

## Control Flow
The file has no independent assembly flow. Defining `LSI` changes `pmon.S` behavior, most notably the PMON vector base.

## Dependencies
Depends entirely on `pmon.S` and whatever that file includes, especially `regs.S`.

## Integration Points
Provides an LSI-specific object from the common PMON implementation so board makefiles can select the right monitor vector layout.

## Risks
Any change in `pmon.S` affects this target. If `LSI` is not the only expected selector, vector-base mistakes can jump into the wrong firmware table.

## Test/Build Signals
Assemble this file and inspect that PMON vector references use the LSI base. Runtime testing should call basic monitor services such as `outbyte` and `get_mem_info`.
