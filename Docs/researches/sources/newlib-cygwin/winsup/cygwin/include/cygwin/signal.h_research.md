# Research: sources/newlib-cygwin/winsup/cygwin/include/cygwin/signal.h

## Purpose
Defines Cygwin's architecture-specific machine context, POSIX signal payload structures, `siginfo_t` codes, `sigaction`, alternate-stack support, and signal-management prototypes.

## Important APIs/Data Structures
Important declarations include functions `psiginfo`, `sigwait`, `sigwaitinfo`, `sighold`, `sigignore`, `sigrelse`, `sigset`, `sigqueue`, `siginterrupt`; structs `_uc_fpxreg`, `_uc_xmmreg`, `_fpstate`, `__attribute__`, `sigevent`, `_sigcommune`, `sigaction`, `_neon128`, `sigval`; typedefs `sigval_t`, `sigevent_t`, `siginfo_t`; and macros/constants `ARM64_MAX_BREAKPOINTS`, `ARM64_MAX_WATCHPOINTS`, `__COPY_CONTEXT_SIZE`, `__SI_PAD_SIZE`, `max(a,b)`, `__uint32_size(__x)`, `__SI_CYG_PAD`, `SI_USER`, `SI_ASYNCIO`, `SI_MESGQ`, `SI_TIMER`, `SI_QUEUE`, `SI_KERNEL`, `ILL_ILLOPC`, `ILL_ILLOPN`, `ILL_ILLADR`, `ILL_ILLTRP`, `ILL_PRVOPC`, and 74 more. The header role is Cygwin-private public ABI include, C/C++ linkage guarded declarations, function prototype provider, ABI data-layout provider, large macro constant namespace.

## Control Flow
At compile time, the include path enters through the `_CYGWIN_SIGNAL_H` guard; then imports `bits/wordsize.h` before exposing local declarations; conditional blocks gate declarations on `_CYGWIN_SIGNAL_H`, `__cplusplus`, `defined(__x86_64__)`, `__POSIX_VISIBLE >= 199309`, `__INSIDE_CYGWIN__`, and 6 more; consumer control flow is external: callers allocate any required structures, invoke the declared API, and interpret returned status values or filled buffers.

## Dependencies
direct includes: `bits/wordsize.h`; Cygwin runtime headers and Newlib type definitions.

## Integration Points
Integrates process, terminal, login-accounting, signal, debugger, and wait-status consumers with Cygwin's Unix-on-Windows ABI.

## Risks
structure and typedef changes can break ABI or binary compatibility; macro value changes can silently alter caller behavior or wire-format interpretation; feature-test or architecture guards can expose different APIs across builds; machine-context layouts must stay aligned with debugger and Windows context assumptions.

## Test/Build Signals
compile a translation unit that includes this header under C and C++ modes when linkage guards are present; link callers against the Cygwin/Newlib runtime implementations for the declared functions; check `sizeof`, alignment, and field-offset expectations for exported structures on supported architectures; preprocessor tests should confirm important constants remain available with expected values.
