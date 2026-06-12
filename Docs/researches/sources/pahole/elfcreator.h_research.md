# Research: sources/pahole/elfcreator.h

## Purpose
`elfcreator.h` declares a small libelf-based writer used to create a new ELF file from an existing `Elf *`, copy sections into it, and finalize headers/dynamic metadata.

## Important APIs/Data Structures
- `typedef struct elf_creator ElfCreator;` hides the implementation.
- `elfcreator_begin(char *path, Elf *elf)` starts writing a new output file based on an existing ELF.
- `elfcreator_copy_scn(ElfCreator *ctor, Elf_Scn *scn)` copies one section from the old ELF into the new ELF.
- `elfcreator_end(ElfCreator *ctor)` finalizes program headers, fixes dynamic entries, writes, closes, and frees.

## Control Flow
Consumers create an `ElfCreator`, copy selected sections, and call `elfcreator_end()`. The header itself contains no logic, only the lifecycle contract.

## Dependencies
It depends on `<gelf.h>` for `Elf` and `Elf_Scn`. The implementation depends on file descriptors, libelf update modes, and dynamic-section constants.

## Integration Points
The interface is a section-level bridge for code that needs to rewrite ELF files while preserving much of the original metadata. It integrates with libelf callers that already have an input `Elf *`.

## Risks
The lifecycle is manual: failing to call `elfcreator_end()` after `elfcreator_begin()` can leak file descriptors and leave an incomplete output file. `path` is a mutable `char *` in the signature but is stored as `const char *` internally, so ownership and lifetime must be managed by the caller.

## Test/Build Signals
Build requires libelf/GElf headers. Tests should construct an output ELF from a known input, copy sections, and validate the result with `readelf` or libelf, especially for dynamic binaries where program-header and dynamic-entry fixups matter.
