# Research: sources/uclibc-ng/libc/sysdeps/linux/sparc/bits/siginfo.h

## Purpose
This file describes `sparc` signal ABI details: signal numbers, handler frame access, alternate-stack flags, or the saved machine context layout passed between the kernel and libc signal code.

## Important APIs/Data Structures
- Macros/constants: `__have_sigval_t`, `__have_siginfo_t`, `__SI_MAX_SIZE`, `__SI_PAD_SIZE`, `si_pid`, `si_uid`, `si_timerid`, `si_overrun`, `si_status`, `si_utime`, `si_stime`, `si_value`, `si_int`, `si_ptr`, `si_addr`, `si_trapno`, `si_band`, `si_fd`, `si_call_addr`, `si_syscall`, `si_arch`, `SI_ASYNCNL`, `SI_TKILL`, `SI_SIGIO`, `SI_ASYNCIO`, `SI_MESGQ`, `SI_TIMER`, `SI_QUEUE`, and 47 more.
- Typedefs: `sival_int`, `si_signo`, `sigev_value`.

## Control Flow
There is no runtime control flow. Inclusion is guarded by preprocessor checks, then consumers see architecture constants, typedefs, structs, or inline assembly macros. Conditional blocks select feature-test, ABI, FPU, word-size, endian, or PIC variants at compile time.

## Dependencies
Direct includes: None found in this file. External coupling: public libc headers that include this private architecture header.

## Integration Points
Included indirectly by standardized public headers such as `<sys/mman.h>`, `<sys/shm.h>`, `<fenv.h>`, `<setjmp.h>`, `or <sys/socket.h>` after feature-test macros have been applied.

## Risks
ABI drift: constants, type widths, or struct padding must match the Linux kernel and historical uClibc public ABI exactly. Feature-test or architecture conditionals can expose different values to different translation units if compiler target macros are wrong.

## Test/Build Signals
Compile a minimal `sparc` translation unit including the corresponding public header and verify no conflicting typedef or macro values appear.
