# Research: sources/uclibc-ng/libc/sysdeps/linux/sparc64/sigaction.c

## Purpose
Implements SPARC-specific `sigaction` translation between libc and kernel layouts, including signal-return trampoline selection.

## Important APIs/Data Structures
Symbols: `__libc_sigaction ->sigaction`, `__libc_sigaction`, `if. Data structures/types include sigaction`, `kernel_sigaction`.

## Control Flow
The wrapper copies user `struct sigaction` into a kernel layout, installs the appropriate restorer stub/flag combination, performs `rt_sigaction`, and copies old action state back on success.

## Dependencies
Includes `string.h`, `syscall.h`, `sysdep.h`, `sys/signal.h`, `errno.h`, `bits/kernel_sigaction.h. Depends on local sysdep.h assembler macros and hidden-symbol conventions. Depends on bits/kernel_sigaction.h` for the kernel signal-action ABI layout.

## Integration Points
Integrates with public `sigaction`, kernel `rt_sigaction`, and signal handler return paths through the installed restorer trampoline address.

## Risks
Trap numbers and syscall error polarity must match the running SPARC Linux ABI. Signal restorer addresses are security- and correctness-sensitive because the kernel resumes user execution through them.

## Test/Build Signals
Compile the C object with SPARC target headers and run ABI-level libc tests where available. Signal tests should install handlers with and without `SA_SIGINFO` and verify return to interrupted code.
