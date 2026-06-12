# Research: sources/uclibc-ng/ldso/ldso/microblaze/elfinterp.c

## Purpose
Implements MicroBlaze-specific relocation interpretation and lazy function binding.

## Important APIs and Data Structures
Key routines are `_dl_linux_resolver`, `_dl_parse`, `_dl_do_reloc`, `_dl_do_lazy_reloc`, `_dl_parse_lazy_relocation_information`, `and _dl_parse_relocation_information. It uses struct elf_resolve`, `struct dyn_elf`, `struct r_scope_elem`, ELF symbols, relocation entries, and dynamic-table addresses.

## Control Flow
Lazy calls enter `_dl_linux_resolver`, which resolves a `DT_JMPREL` symbol via `_dl_find_hash`, patches the relocation address, and returns the function address. Load-time relocation iterates records in `_dl_parse` and applies MicroBlaze relocations in `_dl_do_reloc`, including absolute/GOT/PLT, relative, COPY, and TLS cases present in the file. `_dl_do_lazy_reloc` handles lazy PLT entries.

## Dependencies
Depends on `ldso.h`, `MicroBlaze relocation constants`, `_dl_find_hash`, `_dl_debug_lookup`, `_dl_memcpy`, `_dl_exit`, debug globals, and TLS helpers when enabled.

## Integration Points
Called from generic relocation code and from `microblaze/resolve.S` for first-call PLT binding.

## Risks
MicroBlaze has instruction-encoded relocation forms; incorrect arithmetic or unsupported relocations can break code sequences rather than only data pointers. COPY and TLS relocations require accurate symbol metadata.

## Test and Build Signals
Run MicroBlaze binaries with external function calls, shared global data, COPY relocations, and TLS variables. Lazy binding should patch PLT entries after first call.
