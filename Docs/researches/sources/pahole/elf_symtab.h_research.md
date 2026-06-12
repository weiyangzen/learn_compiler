# Research: sources/pahole/elf_symtab.h

## Purpose
`elf_symtab.h` defines the symbol-table wrapper API used by pahole CTF and ELF processing code. It provides lightweight accessors and iteration macros over GElf symbols, including support for extended section indexes.

## Important APIs/Data Structures
- `struct elf_symtab` holds `nr_syms`, symbol data, string data, optional extended section-index data, and the table name.
- `elf_symtab__new()` and `elf_symtab__delete()` are implemented in `elf_symtab.c`.
- Inline accessors expose name, type, section, binding, visibility, size, and value from `GElf_Sym`.
- `elf_sym__is_local_function()` and `elf_sym__is_local_object()` identify named, defined function/object symbols.
- `elf_sym__get()` uses `gelf_getsymshndx()` and normalizes non-`SHN_XINDEX` section indexes.
- `elf_symtab__for_each_symbol` and `elf_symtab__for_each_symbol_index` iterate symbols.

## Control Flow
The header contributes inline logic only. Iteration macros run a `for` loop across `symtab->nr_syms`; the extended-index version conditionally executes its body only when `elf_sym__get()` succeeds.

## Dependencies
It includes `<stdbool.h>`, `<stdint.h>`, `<gelf.h>`, and `<elf.h>`. Runtime data ownership and actual section loading are delegated to the implementation and libelf.

## Integration Points
`libctf.h` builds its `ctf__for_each_symtab_function` and `ctf__for_each_symtab_object` macros on top of these iteration macros and accessors. Any code that needs stable symbol names must keep the owning `Elf *` and string table data alive.

## Risks
`elf_sym__name()` directly indexes `symstrs->d_buf + sym->st_name` with no local bounds check. `elf_symtab__for_each_symbol` calls `gelf_getsym()` in the loop initializer before testing `nr_syms`, so malformed symbol data could expose unchecked failure behavior. The local-function/object names are slightly misleading because binding is not checked, only type/name/defined-section.

## Test/Build Signals
Compilation verifies libelf/GElf availability. Tests should iterate real ELF files with normal and extended section indexes, check that symbol names resolve through the linked string table, and verify the filter helpers on undefined, anonymous, object, and function symbols.
