# Research: sources/newlib-cygwin/include/aout/reloc.h

## Purpose
This header defines relocation type identifiers for a.out files that use extended relocation information, notably SPARC and AMD 29000-style formats. It also provides a parallel list of printable relocation type names.

## Important APIs/Data Structures
The central API is `enum reloc_type`, containing simple absolute relocations, PC-relative displacements, SPARC word-displacement and high/low split relocations, PIC/base-relative forms, jump-table and dynamic-linking forms, 29K forms, and `NO_RELOC`. `RELOC_TYPE_NAMES` is a comma-separated string initializer list aligned with the enum order for diagnostics or tables.

## Control Flow
The file is guarded by `_RELOC_H_READ_` and otherwise has no control flow. Consumers include the enum and use relocation codes as indexes into handler tables or name arrays.

## Dependencies
The header is standalone and does not include other files. Its enum overlaps conceptually with relocation enums in broader a.out headers, so include order and duplicate enum definitions matter.

## Integration Points
It integrates with assemblers, linkers, object dumpers, and BFD back ends that decode or display a.out extended relocation entries. The name list is intended to keep textual output synchronized with the enum sequence.

## Risks
The string list must remain in exact order with `enum reloc_type`; adding or reordering enum values without updating `RELOC_TYPE_NAMES` breaks diagnostics and table indexing. This header's enum is not identical to the one in `aout64.h`, so mixing both in one translation unit can cause conflicts or semantic mismatches.

## Test/Build Signals
Compile tests should ensure the guard prevents duplicate inclusion. Runtime/object tests should decode representative relocation records and verify that both handler dispatch and printed names match the expected relocation type.
