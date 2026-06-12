# Research: sources/pahole/libctf.h

## Purpose
`libctf.h` declares the CTF reader/writer support used by pahole. It defines the main `struct ctf`, byte-order helpers, symbol filters, CTF record builders, string access, symtab loading, and symbol iteration macros.

## Important APIs/Data Structures
- `struct ctf` stores loaded/encoded CTF buffer state, associated `Elf *`, optional `elf_symtab`, ELF header, three `gobuffer` builders, string table pointer, filename, size, byte-order state, file descriptor, word size, and next type index.
- Lifecycle: `ctf__new()`, `ctf__delete()`, `ctf__load()`.
- Accessors: `ctf__get_buffer()`, `ctf__get_size()`, `ctf__string()`.
- Encoding/build declarations: base types, short types, forward declarations, arrays, members, structs, parameters, function types, enums, functions, objects, strings, and `ctf__encode()`.
- `ctf__for_each_symtab_function` and `ctf__for_each_symtab_object` filter ELF symbols through libctf predicates.

## Control Flow
The header contains declarations and iteration macros. The macros loop over all symbols in the loaded `elf_symtab` and skip entries rejected by `ctf__ignore_symtab_function()` or `ctf__ignore_symtab_object()`.

## Dependencies
It includes standard fixed-width types, `<elf.h>`, `gobuffer.h`, and `elf_symtab.h`. Several declared functions use CTF record structures and string helpers defined in other local headers/source files.

## Integration Points
The header bridges ELF symbol loading, CTF section parsing, CTF binary record construction, and string-table management. It is used by code that wants to read `.SUNW_ctf`, emit CTF records from DWARF/BTF data, or associate CTF function/object records with ELF symbols.

## Risks
`ctf__encode()` is declared here, but in the observed `libctf.c` implementation it is inside a disabled `#if 0` block, making this declaration a potential link-time trap if no other implementation is present. The iteration macros require `ctf->symtab` to be loaded and valid. The `struct ctf` fields are public, so callers can bypass lifecycle invariants.

## Test/Build Signals
Header compilation checks GElf/libelf and local gobuffer/symtab availability. Link tests should specifically verify whether `ctf__encode()` is available in the configured build. Runtime tests should load a CTF section, load symtab data, and iterate filtered functions/objects.
