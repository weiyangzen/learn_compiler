# Research: sources/uclibc-ng/ldso/ldso/bfin/elfinterp.c

## Purpose
Implements Blackfin FDPIC relocation interpretation and lazy function binding. It handles function descriptors rather than plain code pointers.

## Important APIs/Data Structures
Exports `_dl_linux_resolver`, `_dl_parse_lazy_relocation_information`, `_dl_parse_relocation_information`, `and _dl_parse_copy_information. Uses struct funcdesc_value`, `struct symbol_ref`, `struct elf_resolve`, `ELF_RELOC`, `DL_RELOC_ADDR`, `and _dl_funcdesc_for`.

## Control Flow
Lazy resolution reads the jump relocation, resolves the symbol through global scope or fallback lookup, builds a `(entry_point`, `got_value) descriptor`, `patches the GOT entry`, `and returns it. Eager relocation walks records and supports R_BFIN_BYTE4_DATA`, `R_BFIN_FUNCDESC_VALUE`, `and R_BFIN_FUNCDESC; lazy relocation pre-adjusts FUNCDESC_VALUE` entries to local load addresses.

## Dependencies
Depends on FDPIC load-address support, symbol lookup, debug hooks, and architecture assembly in `resolve.S`. It includes Blackfin C runtime relocation support when not building `libdl`.

## Integration Points
Called from `_dl_fixup` for normal and PLT relocations. `resolve.S` tail-calls into `_dl_linux_resolver` when a lazy PLT entry is first used.

## Risks
Packed/unaligned relocation writes are handled specially; mistakes can corrupt function descriptors. Missing non-weak symbols abort. Copy relocations are declared unsupported and ignored.

## Test/Build Signals
Runtime tests should call lazily bound functions across FDPIC DSOs and verify descriptors contain the callee entry and callee GOT. Build requires Blackfin relocation constants and FDPIC structs.
