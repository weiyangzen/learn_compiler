# Research: sources/newlib-cygwin/include/elf/mt.h

## Purpose
Defines MS1/MT ELF relocations, CPU flags, and memory-mapped stack constants.

## Important APIs/Data Structures
Exports `elf_mt_reloc_type`, with no-op, 16/32-bit, 32-bit PC-relative, PC16, high-16, and low-16 relocations. It also defines CPU flags for MRISC, MRISC2, and MS2, the CPU mask/all-flags macros, and `MT_STACK_VALUE`/`MT_STACK_SIZE`.

## Control Flow
No runtime control flow exists.

## Dependencies
Includes `elf/reloc-macros.h`.

## Integration Points
Assembler/linker relocation handling, object CPU compatibility checks, linker script memory maps, and readelf display consume these definitions.

## Risks
CPU flag values are compact and mutually exclusive, so merge logic must reject incompatible CPUs. Stack constants must stay synchronized with target linker layout.

## Test/Build Signals
MT target build success, relocation-name decoding, CPU flag tests, high/low relocation tests, and stack address layout tests provide coverage.
