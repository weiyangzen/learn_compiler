# Research: sources/uclibc-ng/libc/sysdeps/linux/sparc/sigreturn_stub.S

## Purpose
Defines tiny signal-restorer trampolines that invoke the SPARC Linux sigreturn traps used by installed signal handlers.

## Important APIs/Data Structures
Symbols: `__rt_sigreturn_stub`, `__sigreturn_stub`.

## Control Flow
The trampoline loads the sigreturn syscall number and immediately enters the SPARC trap; it does not return through normal C control flow.

## Dependencies
Includes `sysdep.h. Uses Linux syscall numbers __NR_rt_sigreturn`, `__NR_sigreturn. Depends on local sysdep.h` assembler macros and hidden-symbol conventions.

## Integration Points
Integrates with public `sigaction`, kernel `rt_sigaction`, and signal handler return paths through the installed restorer trampoline address.

## Risks
Trap numbers and syscall error polarity must match the running SPARC Linux ABI. Signal restorer addresses are security- and correctness-sensitive because the kernel resumes user execution through them.

## Test/Build Signals
Assemble/link the SPARC target objects with the configured cross toolchain. Signal tests should install handlers with and without `SA_SIGINFO` and verify return to interrupted code.
