# Research: sources/valgrind/coregrind/m_syswrap/syscall-ppc64le-linux.S

## Purpose
This file implements the little-endian PPC64 Linux client syscall trampoline. It supports both traditional `sc` and POWER9 `scv 0` syscall instructions while preserving Valgrind's signal-mask and interruption-fixup protocol.

## Important APIs/Data Structures
The exported entry point is `ML_(do_syscall_for_client_WRK)` with ELFv2 local-entry handling and fallback ELFv1 descriptor support. It reads guest GPR3 through GPR9, where GPR9 carries the `SC_FLAG` or `SCV_FLAG` selector, and writes GPR3 plus CR0.SO for `sc`.

Exports include `ML_(blksys_setup)`, `restart`, `complete`, `committed`, and `finished` as `.quad` addresses.

## Control Flow
The function saves GPR27-GPR31, LR, and GPR9, installs `sysmask`, loads guest syscall arguments, selects `sc` or `scv 0`, commits GPR3, commits CR0.SO only for `sc`, restores `postmask`, and returns zero. Sigmask failure returns a nonzero value with `0x8000` set.

## Dependencies
It includes `pub_core_basics_asm.h`, `pub_core_vkiscnums_asm.h`, and `libvex_guest_offsets.h`, guarded by `VGP_ppc64le_linux`. It depends on `_CALL_ELF`, POWER9 assembler support for `scv 0`, and `SC_FLAG`/`SCV_FLAG` consistency with core syscall headers and `m_syscall.c`.

## Integration Points
This trampoline integrates with PPC64LE syswrap and with restart/commit fixup via exported labels. It is paired with PPC64LE Valgrind-owned syscall logic in `m_syscall.c`, which also distinguishes `sc` and `scv`.

## Risks
A comment warns that code between labels `2` and `3` is coupled to calculations in `syswrap-main.c`; moving instructions there can break restart/complete classification. `scv` does not update CR, so writing CR0.SO on that path would fabricate an error flag.

## Test/Build Signals
Signals include PPC64LE ELFv2 build success, `sc` and `scv` syscall paths, CR0.SO tests for `sc`, negative-return error tests for `scv`, and interrupted syscall tests around labels `2` and `3`.
