# Research: sources/musl/arch/sh/bits/user.h

## Purpose
This sh bits header contributes architecture-specific definitions for `user` to musl public headers. Its purpose is to pin constants, register layouts, structure sizes, or feature masks to the Linux ABI for sh.

## Important APIs/Data Structures
- Macros/constants: `REG_REG0`, `REG_REG15`, `REG_PC`, `REG_PR`, `REG_SR`, `REG_GBR`, `REG_MACH`, `REG_MACL`, `REG_SYSCALL`, `REG_FPREG0`, `REG_FPREG15`, `REG_XFREG0`, `REG_XFREG15`, `REG_FPSCR`, `REG_FPUL`, `ELF_NGREG`.
- Typedefs: `elf_greg_t`, `elf_fpregset_t`.
- Struct references/definitions: `user_fpu_struct`, `user`.

## Control Flow
- There is little or no standalone runtime control flow; the file is consumed at preprocessing/compilation time.
- Conditional macros and feature-test guards select which constants, aliases, and declarations become visible to including translation units.
- Any inline helpers execute only when generic musl code includes this header and calls them.

## Dependencies
- No direct `#include` dependencies are visible in this file.
- It depends on the sh compiler backend accepting the inline assembly, register names, structure packing, and ABI constants used here.

## Integration Points
- Integrated by musl's architecture selection for `sh` builds; generic libc code includes this path through arch-specific include search order.
- Public headers include this bits file to expose ABI-correct constants without duplicating per-arch definitions in generic headers.

## Risks
- ABI drift is the major risk: a wrong constant, register constraint, structure offset, or relocation value can compile cleanly but fail only on the target architecture.
- Public or kernel-facing structure layouts must preserve padding and integer widths because applications and syscalls observe them directly.

## Additional Notes
- The local scan found 16 distinct macro names; this is a strong indication the file is ABI/namespace sensitive.
- Structure names referenced here include `user_fpu_struct`, `user`; layout-sensitive consumers should be checked before changing fields.

## Test/Build Signals
- Build signal: compile musl for `sh` and ensure headers assemble under the supported compiler modes.
- ABI signal: compare structure sizes/offsets and constants against kernel headers for the target architecture.
