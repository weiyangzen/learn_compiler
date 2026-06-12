# Research: sources/uclibc-ng/libc/sysdeps/linux/sparc/sys/user.h

## Purpose
Exposes SPARC32 system ABI structures and constants for debugger, core-file, ptrace, user-register, or ucontext consumers.

## Important APIs/Data Structures
Key macros/constants: `_SYS_USER_H=1`, `NBPG=0x2000`, `UPAGES=1`, `SUNOS_CORE_MAGIC=0x080456. Data structures/types include sunos_regs`, `sunos_fpqueue`, `sunos_fp`, `sunos_fpu`, `user`.

## Control Flow
There is no runtime control flow in this header. Compile-time consumers include the constants, typedefs, structures, or inline assembly macros and rely on their binary layout matching the SPARC ABI.

## Dependencies
Has no explicit include dependency beyond the enclosing uClibc build rules and assembler/compiler defaults.

## Integration Points
Consumed by public SPARC32-facing headers and by debuggers, core dump readers, signal/context code, and ptrace clients requiring exact register layouts.

## Risks
Trap numbers and syscall error polarity must match the running SPARC Linux ABI. Public binary layouts must stay synchronized with Linux/SPARC64 kernel UAPI and uClibc feature-test visibility rules.

## Test/Build Signals
Compile representative public headers that include this bits/sys header under the relevant feature-test macros. ABI checks should compare structure sizes, offsets, constants, and syscall flag values against kernel headers for SPARC64/SPARC.
