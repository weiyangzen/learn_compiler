# Research: sources/musl/arch/s390x/bits/user.h

## Purpose
This s390x bits header contributes architecture-specific definitions for `user` to musl public headers. Its purpose is to pin constants, register layouts, structure sizes, or feature masks to the Linux ABI for s390x.

## Important APIs/Data Structures
- Macros/constants: `ELF_NGREG`, `PAGE_MASK`, `NBPG`, `UPAGES`, `HOST_TEXT_START_ADDR`, `HOST_STACK_END_ADDR`.
- Typedefs: `d`, `fpc`.
- Struct references/definitions: `_user_psw_struct`, `_user_fpregs_struct`, `_user_per_struct`, `_user_regs_struct`, `user`.
- Assembly labels/globals: `unsigned`.

## Control Flow
- There is little or no standalone runtime control flow; the file is consumed at preprocessing/compilation time.
- Conditional macros and feature-test guards select which constants, aliases, and declarations become visible to including translation units.
- Any inline helpers execute only when generic musl code includes this header and calls them.

## Dependencies
- No direct `#include` dependencies are visible in this file.
- It depends on the s390x compiler backend accepting the inline assembly, register names, structure packing, and ABI constants used here.

## Integration Points
- Integrated by musl's architecture selection for `s390x` builds; generic libc code includes this path through arch-specific include search order.
- Public headers include this bits file to expose ABI-correct constants without duplicating per-arch definitions in generic headers.

## Risks
- ABI drift is the major risk: a wrong constant, register constraint, structure offset, or relocation value can compile cleanly but fail only on the target architecture.
- Public or kernel-facing structure layouts must preserve padding and integer widths because applications and syscalls observe them directly.

## Additional Notes
- The local scan found 6 distinct macro names; this is a strong indication the file is ABI/namespace sensitive.
- Structure names referenced here include `_user_psw_struct`, `_user_fpregs_struct`, `_user_per_struct`, `_user_regs_struct`, `user`; layout-sensitive consumers should be checked before changing fields.

## Test/Build Signals
- Build signal: compile musl for `s390x` and ensure headers assemble under the supported compiler modes.
- ABI signal: compare structure sizes/offsets and constants against kernel headers for the target architecture.
