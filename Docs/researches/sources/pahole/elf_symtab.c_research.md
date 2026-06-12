# Research: sources/pahole/elf_symtab.c

## Purpose
`elf_symtab.c` loads an ELF symbol table and its associated string table into a small `struct elf_symtab` wrapper. It also handles optional extended section index data for symbol tables that use `SHN_XINDEX`.

## Important APIs/Data Structures
- `elf_symtab__new(const char *name, Elf *elf)` locates a symbol table, loads symbol data, loads linked string-table data, and records symbol count.
- `elf_symtab__delete()` frees the wrapper and duplicated table name.
- `struct elf_symtab` is defined in `elf_symtab.h` and stores `syms`, `symstrs`, optional `syms_sec_idx_table`, `nr_syms`, and `name`.

## Control Flow
Creation defaults `name` to `.symtab`, finds the named section via `elf_section_by_name()`, reads its header, allocates the wrapper, and duplicates the name. It then obtains the symbol data, records the optional extended index section number via `elf_scnshndx()`, follows `sh_link` to load the string table, validates any `SHT_SYMTAB_SHNDX` section, and computes `nr_syms` as `sh_size / sh_entsize`. Any failure path releases the duplicated name and wrapper before returning `NULL`.

## Dependencies
The file depends on libelf/GElf types and helpers, plus `dutil.h` for `zalloc()`/`zfree()` and `elf_section_by_name()`. It also uses standard allocation/string headers.

## Integration Points
`libctf.c` calls `elf_symtab__new(".symtab", ctf->elf)` through `ctf__load_symtab()`. The inline accessors and iteration macros in `elf_symtab.h` provide the main consumer-facing interface after this loader succeeds.

## Risks
The code assumes `sh_entsize` is nonzero when computing `nr_syms`. It stores `Elf_Data *` owned by libelf rather than copying buffers, so the parent `Elf *` must outlive the `struct elf_symtab`. Validation of the extended section index table is present, but failure collapses to `NULL` without detailed diagnostics.

## Test/Build Signals
Build signals include successful linkage against libelf and the local `dutil` helpers. Useful tests should cover a normal `.symtab`, a missing symbol table, a custom table name, and an ELF with `SHT_SYMTAB_SHNDX` so `elf_sym__get()` can be verified with extended indices.
