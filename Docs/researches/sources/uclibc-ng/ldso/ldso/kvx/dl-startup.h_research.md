# Research: sources/uclibc-ng/ldso/ldso/kvx/dl-startup.h

## Purpose
Defines KVX startup assembly and bootstrap relocation handling for the dynamic loader.

## Important APIs/Data Structures
Defines `_start`, `_dl_start_user`, `GET_ARGV`, `and PERFORM_BOOTSTRAP_RELOC. Uses KVX registers`, `_dl_start`, `_dl_skip_args`, `_dl_fini`, `and relocations R_KVX_NONE`, `R_KVX_JMP_SLOT`, `and R_KVX_RELATIVE`.

## Control Flow
Startup passes the original stack to `_dl_start`, restores the stack, computes GOT-relative `_dl_skip_args` and `_dl_fini`, adjusts `argc` and the stack, then indirect-calls the user entry with `_dl_fini` in the expected argument register. Bootstrap relocation patches jump slots and relative entries.

## Dependencies
Depends on KVX assembly syntax, stack alignment to 32 bytes, and the KVX ELF ABI.

## Integration Points
Included by `dl-startup.c` to specialize early process entry and final transfer to the executable.

## Risks
Only a small relocation set is supported during bootstrap. Stack and register assumptions come from the ported glibc logic and must match the kernel ABI.

## Test/Build Signals
Assembler success validates syntax. Runtime validation includes normal dynamic executable startup and standalone loader argument skipping.
