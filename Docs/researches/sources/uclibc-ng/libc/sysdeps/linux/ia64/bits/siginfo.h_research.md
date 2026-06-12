# Research: sources/uclibc-ng/libc/sysdeps/linux/ia64/bits/siginfo.h

## Purpose

`sources/uclibc-ng/libc/sysdeps/linux/ia64/bits/siginfo.h defines ia64 siginfo_t`, `sigevent`, `and signal code constants. It is scoped to the ia64` Linux ABI in this source set.

## Important APIs and Data Structures

Important macros include `__have_sigval_t`, `__have_siginfo_t`, `__SI_MAX_SIZE`, `__SI_PAD_SIZE`, `si_pid`, `si_uid`, `si_timerid`, `si_overrun`, `si_status`, `si_utime`, `si_stime`, `si_value`, `si_int`, `si_ptr. Important structures include siginfo`, `sigevent. Typedefs include typedef union sigval`, `typedef struct siginfo`, `typedef struct sigevent. Build variables and targets include SI_ASYNCNL = -60,		/* Sent by asynch name lookup completion.  */`, `SI_TKILL = -6,		/* Sent by tkill.  */`, `SI_KERNEL = 0x80		/* Send by kernel.  */`, `ILL_ILLOPC = 1,		/* Illegal opcode.  */`, `FPE_INTDIV = 1,		/* Integer divide by zero.  */`, `SEGV_MAPERR = 1,		/* Address not mapped to object.  */`, `BUS_ADRALN = 1,		/* Invalid address alignment.  */`, `TRAP_BRKPT = 1,		/* Process breakpoint.  */`, `CLD_EXITED = 1,		/* Child has exited.  */`, `POLL_IN = 1,			/* Data input available.  */`, `SIGEV_SIGNAL = 0,		/* Notify via signal.  */`, `SIGEV_THREAD_ID = 4		/* Send signal to specific thread.  */`.

## Control Flow

There is no runtime control flow. Preprocessor guards ensure the header is reached through the intended public wrapper, then constants, typedefs, structures, and inline assembly macros are made available to consumers at compile time.

## Dependencies

The file has no direct `#include` lines in this source, so its dependencies are the assembler or compiler context that includes it, the architecture ABI, and the surrounding uClibc build rules.

## Integration Points

It is consumed indirectly by public libc headers such as `<fcntl.h>`, `<sys/mman.h>`, `<setjmp.h>`, `<sys/syscall.h>`, `<math.h>`, `or related wrappers; consumers should include those public headers rather than this bits/` file directly.

## Risks

The main risk is ABI drift. Numeric constants, structure packing, register indices, and guard behavior must match the Linux kernel and uClibc public headers exactly, because applications may bake these values into binaries.

## Test and Build Signals

Useful signals are cross-building uClibc for `ia64; compiling small translation units that include the public wrapper header; running ABI/layout checks for constants`, `sizeof`, offsets, and preprocessor guards.
