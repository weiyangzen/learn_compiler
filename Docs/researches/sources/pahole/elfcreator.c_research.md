# Research: sources/pahole/elfcreator.c

## Purpose
`elfcreator.c` implements an ELF cloning/writing helper around libelf. It creates a new ELF file from an existing `Elf *`, copies sections, rebuilds program headers, and repairs selected dynamic-section pointers.

## Important APIs/Data Structures
- `struct elf_creator` stores output path/fd, new and old `Elf *`, cached ELF header, cached dynamic section/header/data, and the source ELF.
- `elfcreator_begin()` allocates and initializes a writer, opens the output path, starts an `ELF_C_WRITE_MMAP` session, creates the output ELF header, and copies the input ELF header.
- `elfcreator_copy_scn()` creates a new section, copies the source section header, and shallow-copies each `Elf_Data` descriptor.
- `elfcreator_end()` creates program headers, updates dynamic offsets, fixes dynamic entries, writes/ends the ELF, and frees the creator.
- Internal helpers include `clear()`, `get_scn_by_type()`, `update_dyn_cache()`, `get_dyn_by_tag()`, `remove_dyn()`, and dynamic fixup callbacks.

## Control Flow
The normal lifecycle is begin, copy zero or more sections, then end. Finalization counts old program headers, allocates the same number in the new ELF, performs a null update so section offsets become known, refreshes the dynamic cache, copies program headers while adjusting `PT_DYNAMIC` to the new dynamic section offset, then applies fixups for `DT_HASH`, `DT_STRTAB`, `DT_SYMTAB`, `DT_RELA`, `DT_REL`, and `DT_GNU_HASH`. Error handling during begin unlinks the output path; after begin, callers rely on `elfcreator_end()` for cleanup.

## Dependencies
The file depends on libelf/GElf, file I/O (`open`, `close`, `unlink`), dynamic-section constants from ELF headers, and standard memory/string functions.

## Integration Points
This helper is meant for code that filters or rewrites ELF sections while preserving enough dynamic metadata for the result to remain valid. It integrates directly with any code already iterating `Elf_Scn *` sections.

## Risks
`elfcreator_copy_scn()` shallow-copies `Elf_Data` descriptors, so source data lifetime must remain valid until the new ELF is written. `remove_dyn()` decrements `sh_size` by one byte rather than by `sh_entsize`, which looks suspicious for a dynamic table measured in bytes. Dynamic fixup helpers call `get_dyn_by_tag()` and then dereference `dyn` without checking for `NULL`, so missing expected tags can crash. The output mode is `0755`, unusual for generated ELF data files.

## Test/Build Signals
Build requires libelf with GElf APIs. Validation should compare `readelf -S -l -d` before and after section copying, especially for dynamic binaries with and without relocation/hash sections. Error-path tests should cover missing dynamic tags and absent sections.
