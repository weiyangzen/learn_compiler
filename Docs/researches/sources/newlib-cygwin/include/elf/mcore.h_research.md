# Research: sources/newlib-cygwin/include/elf/mcore.h

## Purpose
Defines Motorola MCore ELF relocation numbers and a no-read section flag.

## Important APIs/Data Structures
Exports `elf_mcore_reloc_type`, including absolute 32-bit, several PC-relative immediate encodings, PC-relative JSR, GNU vtable markers, and dynamic relative/copy/glob-dat/jump-slot relocations. It also defines `SHF_MCORE_NOREAD`.

## Control Flow
No runtime control flow exists.

## Dependencies
Includes `elf/reloc-macros.h`. The include guard macro is `_ELF_MORE_H`, while the closing comment says `_ELF_MCORE_H`, so consumers rely on the actual macro name.

## Integration Points
MCore BFD relocation logic and section-flag interpretation use this header.

## Risks
The include guard naming mismatch can confuse maintainers or duplicate-include audits. PC-relative immediate relocations encode scaled fields and require target-specific overflow checks.

## Test/Build Signals
Signals include MCore target build success, readelf decoding, PC-relative immediate relocation tests, dynamic relocation tests if supported, and section flag preservation.
