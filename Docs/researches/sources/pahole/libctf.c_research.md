# Research: sources/pahole/libctf.c

## Purpose
`libctf.c` implements CTF section loading and most CTF binary-record construction helpers. It can locate and decompress `.SUNW_ctf`, manage byte swapping, load ELF symbols, filter symbol table entries for CTF function/object records, and append CTF type/function/object records into grow-only buffers.

## Important APIs/Data Structures
- Symbol filters: `ctf__ignore_symtab_function()` and `ctf__ignore_symtab_object()`.
- Endian helpers: `ctf__get16()`, `ctf__get32()`, `ctf__put16()`, and `ctf__put32()`.
- Lifecycle/loading: `ctf__new()`, `ctf__load()`, `ctf__delete()`, `ctf__load_symtab()`, `ctf__set_strings()`.
- Accessors: `ctf__string()`, `ctf__get_buffer()`, and `ctf__get_size()`.
- Record builders: `ctf__add_base_type()`, `ctf__add_short_type()`, `ctf__add_fwd_decl()`, `ctf__add_array()`, `ctf__add_short_member()`, `ctf__add_full_member()`, `ctf__add_struct()`, `ctf__add_parameter()`, `ctf__add_function_type()`, `ctf__add_enumeration_type()`, `ctf__add_enumerator()`, `ctf__add_function_parameter()`, `ctf__add_function()`, and `ctf__add_object()`.
- Disabled code under `#if 0` contains `ctf__compress()` and `ctf__encode()`.

## Control Flow
`ctf__new()` either attaches to a caller-provided `Elf *` or opens a filename and creates a read-mapped libelf handle, then records ELF class word size. `ctf__load()` searches for `.SUNW_ctf`, validates version and magic, determines byte order, and either copies the raw section or calls `ctf__decompress()` for compressed data. Builder APIs append typed records to `ctf->types`, `ctf->funcs`, and `ctf->objects`, often reserving payload slots and returning positions for later member/parameter writes. `ctf__delete()` releases owned ELF/file resources, gobuffers, symtab, filename, loaded buffer, and the `ctf` object.

## Dependencies
The implementation depends on libelf/GElf, zlib inflate support, standard file/memory APIs, `libctf.h`, `ctf.h` for CTF wire structures/macros, `dutil.h`, `gobuffer.h`, `elf_symtab.h`, and an external `strings` abstraction used through `strings__size()`/`strings__copy()` in disabled encode code.

## Integration Points
This file links CTF handling to ELF symbol tables via `elf_symtab__new()`, to binary record assembly via `gobuffer`, and to string management through `ctf__set_strings()`. The macros in `libctf.h` use the symbol filters here to iterate only eligible functions and objects.

## Risks
`ctf__encode()` is declared in the header but disabled in this source, so callers may hit link failures unless another object supplies it or the build intentionally excludes encoding users. `ctf__decompress()` trusts header offsets enough to allocate based on them before full validation. Several builder routines write directly into offsets returned by `gobuffer__allocate()` and assume callers pass valid `position` values. `ctf__delete()` checks `ctf->in_fd != -1`, but zero-initialized objects attached to caller-provided `Elf *` set `in_fd = -1` only when `elf != NULL`; constructor failure paths must preserve that invariant.

## Test/Build Signals
Build requires libelf, zlib, and CTF structure definitions. Tests should load uncompressed and compressed `.SUNW_ctf`, reject bad magic/version data, verify swapped-endian accessors, load symtabs, filter symbols, and construct representative CTF records. Link tests should verify whether `ctf__encode()` is intentionally unavailable or supplied elsewhere.
