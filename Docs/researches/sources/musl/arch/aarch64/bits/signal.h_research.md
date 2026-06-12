# Research: sources/musl/arch/aarch64/bits/signal.h

## Purpose
This 153-line musl header for the `aarch64` port, defines signal context, sigaltstack, mcontext, ucontext, and related ABI structures for signal delivery on the target. It belongs to the signal and context APIs surface and is consumed through musl's architecture-first include search.

## Important APIs/Data Structures
- No inline functions are declared in this file.
- `MINSIGSTKSZ`
- `SIGSTKSZ`
- `FPSIMD_MAGIC`
- `ESR_MAGIC`
- `EXTRA_MAGIC`
- `SVE_MAGIC`
- `SVE_VQ_BYTES`
- `SVE_VQ_MIN`
- `SVE_VQ_MAX`
- `SVE_VL_MIN`
- `SVE_VL_MAX`
- `SVE_NUM_ZREGS`
- `SVE_NUM_PREGS`
- `sve_vl_valid(vl)`
- `sve_vq_from_vl(vl)`
- `sve_vl_from_vq(vq)`
- `SVE_SIG_ZREG_SIZE(vq)`
- `SVE_SIG_PREG_SIZE(vq)`
- `... 54 more entries`
- `_aarch64_ctx`
- `fpsimd_context`
- `esr_context`
- `extra_context`
- `sve_context`
- `sigaltstack`
- `__ucontext`
- `greg_t`
- `gregset_t`

Key extracted surface: macros/constants: `MINSIGSTKSZ`, `SIGSTKSZ`, `FPSIMD_MAGIC`, `ESR_MAGIC`, `EXTRA_MAGIC`, `SVE_MAGIC`, `SVE_VQ_BYTES`, `SVE_VQ_MIN`, `SVE_VQ_MAX`, `SVE_VL_MIN`, `SVE_VL_MAX`, `SVE_NUM_ZREGS`, `SVE_NUM_PREGS`, `sve_vl_valid(vl)`, `... 58 more entries`; structures/unions: `_aarch64_ctx`, `fpsimd_context`, `esr_context`, `extra_context`, `sve_context`, `sigaltstack`, `__ucontext`; typedefs: `greg_t`, `gregset_t`.

## Control Flow
There is no standalone runtime control flow; the file participates in compile-time ABI selection and lets higher-level libc functions use the correct numeric constants or structure layouts.

## Dependencies
Selected by the musl Makefile/include path through `-I$(srcdir)/arch/aarch64` before `arch/generic`, so it overrides generic fallbacks with target ABI values.

## Integration Points
This file integrates with sigaction(), ucontext APIs, cancellation, and signal trampoline code. In the build it is reached from the active architecture include directory and may shadow `arch/generic` definitions. Public headers under `include/` or internal files under `src/internal` consume the resulting constants, types, and helpers without needing to know which architecture supplied them.

## Risks
Layout drift breaks binary compatibility with the Linux kernel, debuggers, or public libc ABI. Incorrect numeric constants silently misroute syscalls, ioctl/fcntl flags, signal masks, or feature tests. The file is tied to low-level ABI contracts and needs target hardware or emulator validation, not just host compilation.

## Test/Build Signals
Build signal: compile musl for the selected ARCH and ensure public headers including this file compile with `-nostdinc` include ordering. Runtime signal: signal delivery, sigaltstack, and ucontext tests should observe the expected register/context layout.
