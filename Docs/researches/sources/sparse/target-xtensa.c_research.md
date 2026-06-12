# Research: sources/sparse/target-xtensa.c

## Purpose
Defines the Xtensa target descriptor for Sparse, setting LP32 layout, long-double size, fast integer aliases, wchar type, and Xtensa predefined macros.

## Important APIs/Data Structures
Exports `target_xtensa`; internal hooks are `init_xtensa()` and `predefine_xtensa()`. The init hook updates `fast16_ctype`, `fast32_ctype`, unsigned variants, and `wchar_ctype`.

## Control Flow
`target.c` selects `target_xtensa` for `--arch=xtensa`; `target_init()` applies generic LP32 adjustments and then calls this file's `.init`; preprocessing later calls `.predefine` for `__XTENSA__` and `__xtensa__`.

## Dependencies
Uses `symbol.h` for builtin type symbols, `target.h` for descriptor/global ABI fields, and `machine.h` for `MACH_XTENSA` and bitness constants.

## Integration Points
Participates in the shared target table and affects typedef/predefine behavior for Xtensa validation and parsing.

## Risks
The descriptor is compact, so missing target-specific fields fall back to generic defaults; changes should verify whether Xtensa needs unsigned-char, endian, alignment, or wchar deviations.

## Test/Build Signals
Build linkage for `target_xtensa` and architecture validation with `--arch=xtensa` are the primary checks.
