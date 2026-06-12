# Research: sources/musl/include/signal.h

## Purpose
Declares signal numbers/types, `sigaction`, masks, alternate stacks, realtime signal APIs, and signal/thread interaction calls. The file has 304 source lines and belongs to the musl public include surface, so its primary job is source compatibility and ABI/protocol vocabulary rather than implementation.

## Important APIs/Data Structures
Typedefs include `stack_t`, `sig_atomic_t`, `__piduid`. Public records/enums include `sigval`, `sigaction`, `sigevent`. Function declarations include `void`, `__libc_current_sigrtmin`, `__libc_current_sigrtmax`, `kill`, `sigemptyset`, `sigfillset`, `sigaddset`, `sigdelset`, `sigismember`, `sigprocmask`, `sigsuspend`, `sigaction`, `sigpending`, `sigwait`, `sigwaitinfo`, `sigtimedwait`, `sigqueue`, `pthread_sigmask`, plus 15 more. Representative object-like macros/constants include `SIG_BLOCK`, `SIG_UNBLOCK`, `SIG_SETMASK`, `SI_USER`, `SI_KERNEL`, `FPE_INTDIV`, `FPE_INTOVF`, `FPE_FLTDIV`, `FPE_FLTOVF`, `FPE_FLTUND`, `FPE_FLTRES`, `FPE_FLTINV`, `FPE_FLTSUB`, `ILL_ILLOPC`, `ILL_ILLOPN`, `ILL_ILLADR`, `ILL_ILLTRP`, `ILL_PRVOPC`, `ILL_PRVREG`, `ILL_COPROC`, plus 8 more. Function-like macros include `SI_ASYNCNL`, `SI_TKILL`, `SI_SIGIO`, `SI_ASYNCIO`, `SI_MESGQ`, `SI_TIMER`, `SI_QUEUE`, `SIG_HOLD`, `SIGRTMIN`, `SIGRTMAX`, `SS_AUTODISARM`, `SIG_ERR`, `SIG_DFL`, `SIG_IGN`.

## Control Flow
There is no runtime control flow; this is a declaration/constant header. The compile-time path enters through the include guard, imports prerequisite headers, then exposes declarations. Feature-test branches add or suppress extension declarations depending on the caller's requested standards profile.

## Dependencies
Direct includes: `features.h`, `bits/alltypes.h`, `bits/signal.h`. `bits/alltypes.h` type requests: `size_t`, `pid_t`, `uid_t`, `struct_timespec`, `pthread_t`, `pthread_attr_t`, `time_t`, `clock_t`, `sigset_t`. Conditional surfaces depend on `_GNU_SOURCE`, `_BSD_SOURCE`, `_POSIX_SOURCE`, `_POSIX_C_SOURCE`, `_XOPEN_SOURCE`, `__cplusplus`.

## Integration Points
Integrates architecture signal layout from `bits/signal.h`, process APIs, pthread signal delivery, timers, and kernel siginfo/ucontext ABI.

## Risks
`siginfo_t`, `ucontext`, and signal-set layouts must match architecture/kernel delivery conventions; feature guards also affect historical versus POSIX-visible API surfaces.

## Test/Build Signals
Header self-consistency can be checked by compiling a translation unit that includes `sources/musl/include/signal.h` under the default musl feature profile. Additional compile checks should cover strict ISO C, POSIX/XSI, BSD, GNU, and large-file feature macro combinations that this header branches on. Link/build signals come from libc objects exporting the declared symbols and from downstream programs compiling against these prototypes without conflicting declarations.
