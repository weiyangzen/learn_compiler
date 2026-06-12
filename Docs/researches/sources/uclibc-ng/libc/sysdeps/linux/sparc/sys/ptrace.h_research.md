# Research: sources/uclibc-ng/libc/sysdeps/linux/sparc/sys/ptrace.h

## Purpose
Exposes SPARC32 system ABI structures and constants for debugger, core-file, ptrace, user-register, or ucontext consumers.

## Important APIs/Data Structures
Key macros/constants: `_SYS_PTRACE_H=1`, `PT_TRACE_ME=PTRACE_TRACEME`, `PT_READ_I=PTRACE_PEEKTEXT`, `PT_READ_D=PTRACE_PEEKDATA`, `PT_READ_U=PTRACE_PEEKUSER`, `PT_WRITE_I=PTRACE_POKETEXT`, `PT_WRITE_D=PTRACE_POKEDATA`, `PT_WRITE_U=PTRACE_POKEUSER`, `PT_CONTINUE=PTRACE_CONT`, `PT_KILL=PTRACE_KILL`, `PT_STEP=PTRACE_SINGLESTEP`, `PT_DETACH=PTRACE_DETACH. Data structures/types include __ptrace_peeksiginfo_args`, `__ptrace_request`, `__ptrace_setoptions`, `__ptrace_eventcodes`, `__ptrace_peeksiginfo_flags`.

## Control Flow
There is no runtime control flow in this header. Compile-time consumers include the constants, typedefs, structures, or inline assembly macros and rely on their binary layout matching the SPARC ABI.

## Dependencies
Includes `features.h`, `bits/types.h`.

## Integration Points
Consumed by public SPARC32-facing headers and by debuggers, core dump readers, signal/context code, and ptrace clients requiring exact register layouts.

## Risks
Register offsets, stack bias, and frame sizes are ABI-sensitive; small changes can silently break unwinding, signal return, or context switching. Trap numbers and syscall error polarity must match the running SPARC Linux ABI. Public binary layouts must stay synchronized with Linux/SPARC64 kernel UAPI and uClibc feature-test visibility rules.

## Test/Build Signals
Compile representative public headers that include this bits/sys header under the relevant feature-test macros. ABI checks should compare structure sizes, offsets, constants, and syscall flag values against kernel headers for SPARC64/SPARC.
