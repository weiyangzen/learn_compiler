# Research: sources/uclibc-ng/ldso/ldso/aarch64/resolve.S

## Purpose
Provides the AArch64 PLT trampoline entry `_dl_linux_resolve` for lazy function binding.

## Important APIs/Data Structures
Defines register aliases, pointer-size constants, `RELA_SIZE`, and the global function `_dl_linux_resolve`.

## Control Flow
On first PLT call, the trampoline saves argument and SIMD registers, loads the module pointer from the GOT, computes the relocation offset from the GOT entry address, calls `_dl_linux_resolver`, restores registers and link state, and branches to the resolved function address.

## Dependencies
Depends on AArch64 PLT/GOT ABI, `features.h`, and the C resolver `_dl_linux_resolver` implemented in `elfinterp.c`.

## Integration Points
`INIT_GOT` in AArch64 `dl-sysdep.h` stores this routine in the GOT resolver slot. The runtime resolver patches GOT entries so subsequent calls bypass this trampoline.

## Risks
Relocation-index arithmetic is tightly coupled to RELA entry size and linker PLT layout. Any missed register preservation can corrupt the original function call.

## Test/Build Signals
Lazy binding tests on AArch64 should call external functions with varied argument registers and floating/SIMD arguments to validate preservation.
