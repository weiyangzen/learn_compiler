# Research: sources/uclibc-ng/ldso/ldso/x86_64/elfinterp.c

## Purpose
Implements x86_64 ELF relocation handling for the uClibc dynamic loader. It resolves PLT entries lazily, applies RELA relocation records, and exposes parser functions used for both startup relocation and `dlopen` relocation work.

## Important APIs/Data Structures
Key functions are `_dl_linux_resolver`, `_dl_parse`, `_dl_do_reloc`, `_dl_do_lazy_reloc`, `_dl_parse_lazy_relocation_information`, `and _dl_parse_relocation_information. It uses struct elf_resolve`, `struct r_scope_elem`, `ELF_RELOC`, `ElfW(Sym)`, `struct symbol_ref`, `dynamic tags DT_JMPREL`, `DT_SYMTAB`, `DT_STRTAB`, `and relocation constants including R_X86_64_64`, `R_X86_64_PC32`, `R_X86_64_GLOB_DAT`, `R_X86_64_JUMP_SLOT`, `R_X86_64_COPY`, and TLS forms.

## Control Flow
Lazy calls enter `_dl_linux_resolver`, index into `DT_JMPREL`, resolve the symbol in the loaded-module scope, optionally log the binding, patch the GOT slot, and return the resolved target. Eager relocation loops through RELA entries in `_dl_parse`, calls `_dl_do_reloc`, permits unresolved weak symbols, and treats unknown relocation types as loader-fatal errors.

## Dependencies
Depends on `ldso.h`, `x86_64 RELA semantics`, `_dl_find_hash`, `_dl_loaded_modules`, `debug/prelink helpers`, `and TLS build macros. It pairs with x86_64/resolve.S`, which prepares the resolver arguments from the PLT stack frame.

## Integration Points
Selected for x86_64 ldso and libdl builds through architecture make variables. Common loader code calls its parse entry points for relocation tables, while the architecture GOT setup points PLT slot 2 at `_dl_linux_resolve`.

## Risks
Pointer-sized writes, addends, and PC-relative calculations must be exact on 64-bit targets. TLS relocations depend on module IDs and offsets being initialized before relocation. The code intentionally leaves relative relocation to `elf_machine_relative`, so table classification errors can skip required writes.

## Test/Build Signals
Signals include successful x86_64 ldso/libdl builds, lazy binding of external functions, eager relocation under `LD_BIND_NOW`-like paths, copy relocation tests, unresolved weak symbol tests, and TLS dynamic/static model coverage.
