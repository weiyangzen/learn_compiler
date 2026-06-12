# Research: sources/musl/arch/mipsn32/bits/signal.h

## Purpose
This 142-line musl header for the `mipsn32` port, defines signal context, sigaltstack, mcontext, ucontext, and related ABI structures for signal delivery on the target. It belongs to the signal and context APIs surface and is consumed through musl's architecture-first include search.

## Important APIs/Data Structures
- No inline functions are declared in this file.
- `MINSIGSTKSZ`
- `SIGSTKSZ`
- `SA_NOCLDSTOP`
- `SA_NOCLDWAIT`
- `SA_SIGINFO`
- `SA_ONSTACK`
- `SA_RESTART`
- `SA_NODEFER`
- `SA_RESETHAND`
- `SIG_BLOCK`
- `SIG_UNBLOCK`
- `SIG_SETMASK`
- `SI_ASYNCIO`
- `SI_MESGQ`
- `SI_TIMER`
- `__SI_SWAP_ERRNO_CODE`
- `SIGHUP`
- `SIGINT`
- `... 33 more entries`
- `sigcontext`
- `sigaltstack`
- `__ucontext`
- `gregset_t`

Key extracted surface: macros/constants: `MINSIGSTKSZ`, `SIGSTKSZ`, `SA_NOCLDSTOP`, `SA_NOCLDWAIT`, `SA_SIGINFO`, `SA_ONSTACK`, `SA_RESTART`, `SA_NODEFER`, `SA_RESETHAND`, `SIG_BLOCK`, `SIG_UNBLOCK`, `SIG_SETMASK`, `SI_ASYNCIO`, `SI_MESGQ`, `... 37 more entries`; structures/unions: `sigcontext`, `sigaltstack`, `__ucontext`; typedefs: `gregset_t`.

## Control Flow
There is no standalone runtime control flow; the file participates in compile-time ABI selection and lets higher-level libc functions use the correct numeric constants or structure layouts.

## Dependencies
Selected by the musl Makefile/include path through `-I$(srcdir)/arch/mipsn32` before `arch/generic`, so it overrides generic fallbacks with target ABI values.

## Integration Points
This file integrates with sigaction(), ucontext APIs, cancellation, and signal trampoline code. In the build it is reached from the active architecture include directory and may shadow `arch/generic` definitions. Public headers under `include/` or internal files under `src/internal` consume the resulting constants, types, and helpers without needing to know which architecture supplied them.

## Risks
Layout drift breaks binary compatibility with the Linux kernel, debuggers, or public libc ABI. Incorrect numeric constants silently misroute syscalls, ioctl/fcntl flags, signal masks, or feature tests. The file is tied to low-level ABI contracts and needs target hardware or emulator validation, not just host compilation.

## Test/Build Signals
Build signal: compile musl for the selected ARCH and ensure public headers including this file compile with `-nostdinc` include ordering. Runtime signal: signal delivery, sigaltstack, and ucontext tests should observe the expected register/context layout.
