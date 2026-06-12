# Research: sources/musl/arch/loongarch64/bits/signal.h

## Purpose
This 144-line musl header for the `loongarch64` port, defines signal context, sigaltstack, mcontext, ucontext, and related ABI structures for signal delivery on the target. It belongs to the signal and context APIs surface and is consumed through musl's architecture-first include search.

## Important APIs/Data Structures
- No inline functions are declared in this file.
- `MINSIGSTKSZ`
- `SIGSTKSZ`
- `LARCH_NGREG`
- `LARCH_REG_RA`
- `LARCH_REG_SP`
- `LARCH_REG_S0`
- `LARCH_REG_S1`
- `LARCH_REG_A0`
- `LARCH_REG_S2`
- `LARCH_REG_NARGS`
- `SC_USED_FP`
- `SC_ADDRERR_RD`
- `SC_ADDRERR_WR`
- `CONTEXT_INFO_ALIGN`
- `FPU_CTX_MAGIC`
- `FPU_CTX_ALIGN`
- `LSX_CTX_MAGIC`
- `LSX_CTX_ALIGN`
- `... 47 more entries`
- `sigcontext`
- `sctx_info`
- `fpu_context`
- `lsx_context`
- `lasx_context`
- `lbt_context`
- `sigaltstack`
- `__ucontext`
- `gregset_t`

Key extracted surface: macros/constants: `MINSIGSTKSZ`, `SIGSTKSZ`, `LARCH_NGREG`, `LARCH_REG_RA`, `LARCH_REG_SP`, `LARCH_REG_S0`, `LARCH_REG_S1`, `LARCH_REG_A0`, `LARCH_REG_S2`, `LARCH_REG_NARGS`, `SC_USED_FP`, `SC_ADDRERR_RD`, `SC_ADDRERR_WR`, `CONTEXT_INFO_ALIGN`, `... 51 more entries`; structures/unions: `sigcontext`, `sctx_info`, `fpu_context`, `lsx_context`, `lasx_context`, `lbt_context`, `sigaltstack`, `__ucontext`; typedefs: `gregset_t`.

## Control Flow
There is no standalone runtime control flow; the file participates in compile-time ABI selection and lets higher-level libc functions use the correct numeric constants or structure layouts.

## Dependencies
Selected by the musl Makefile/include path through `-I$(srcdir)/arch/loongarch64` before `arch/generic`, so it overrides generic fallbacks with target ABI values.

## Integration Points
This file integrates with sigaction(), ucontext APIs, cancellation, and signal trampoline code. In the build it is reached from the active architecture include directory and may shadow `arch/generic` definitions. Public headers under `include/` or internal files under `src/internal` consume the resulting constants, types, and helpers without needing to know which architecture supplied them.

## Risks
Layout drift breaks binary compatibility with the Linux kernel, debuggers, or public libc ABI. Incorrect numeric constants silently misroute syscalls, ioctl/fcntl flags, signal masks, or feature tests. The file is tied to low-level ABI contracts and needs target hardware or emulator validation, not just host compilation.

## Test/Build Signals
Build signal: compile musl for the selected ARCH and ensure public headers including this file compile with `-nostdinc` include ordering. Runtime signal: signal delivery, sigaltstack, and ucontext tests should observe the expected register/context layout.
