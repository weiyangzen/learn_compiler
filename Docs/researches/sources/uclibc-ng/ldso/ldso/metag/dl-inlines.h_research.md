# Research: sources/uclibc-ng/ldso/ldso/metag/dl-inlines.h

## Purpose
Provides Meta-specific inline helpers for loader segment handling.

## Important APIs and Data Structures
Defines `__dl_is_special_segment` and `__dl_map_segment`. These functions inspect `Elf32_Ehdr` and program-header data and participate in mapping ELF load segments.

## Control Flow
The generic loader uses macros from `metag/dl-sysdep.h` to call these helpers. `__dl_is_special_segment` decides whether a segment needs special treatment, and `__dl_map_segment` maps or adjusts a segment according to Meta ABI constraints.

## Dependencies
Depends on ELF header/program-header definitions and the loader mapping API made visible by inclusion context. It is enabled through `HAVE_DL_INLINES_H`.

## Integration Points
Integrated through `DL_IS_SPECIAL_SEGMENT` and `DL_MAP_SEGMENT` macros in the Meta sysdep header, so generic ELF loading can call architecture-specific code without hard-coding Meta behavior.

## Risks
Incorrect segment classification or mapping can misplace executable or data segments before relocation starts. Since these are inline hooks, type/signature drift with generic loader macros can cause build failures.

## Test and Build Signals
Build Meta ldso and load executables with normal and special program-header layouts. Mapping failures should appear during early ELF load rather than relocation.
