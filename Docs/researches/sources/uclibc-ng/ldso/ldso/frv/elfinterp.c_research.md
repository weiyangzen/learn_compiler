# Research: sources/uclibc-ng/ldso/ldso/frv/elfinterp.c

## Purpose
Implements FR-V FDPIC relocation interpretation and lazy function descriptor binding.

## Important APIs/Data Structures
Exports `_dl_linux_resolver`, `_dl_parse_lazy_relocation_information`, `_dl_parse_relocation_information`, `and _dl_parse_copy_information. Uses struct funcdesc_value`, `struct symbol_ref`, `ELF_RELOC`, `DL_RELOC_ADDR`, `and _dl_funcdesc_for`.

## Control Flow
Lazy resolver finds the jump relocation, resolves the target symbol, builds a function descriptor using the target module's GOT value, patches the GOT entry, and returns the descriptor. Eager relocation handles `R_FRV_32`, `R_FRV_FUNCDESC_VALUE`, `and R_FRV_FUNCDESC`, including local addend handling and descriptor interning. Lazy relocation localizes unresolved descriptor entries to the current module load map.

## Dependencies
Depends on FDPIC support macros, `_dl_find_hash`, `_dl_funcdesc_for`, debug helpers, and FR-V assembly resolver.

## Integration Points
Called from `_dl_fixup`; `resolve.S` uses `_dl_linux_resolver` for first-call PLT binding. Includes FR-V `crtreloc.c` outside `libdl`.

## Risks
Unaligned relocation storage is handled through packed access. Copy relocations are explicitly unsupported and ignored.

## Test/Build Signals
Runtime tests should validate cross-DSO function calls through descriptors, local and global function descriptor relocations, and lazy binding.
