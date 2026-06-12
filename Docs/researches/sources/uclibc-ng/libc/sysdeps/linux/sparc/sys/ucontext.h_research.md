# Research: sources/uclibc-ng/libc/sysdeps/linux/sparc/sys/ucontext.h

## Purpose
Exposes SPARC32 system ABI structures and constants for debugger, core-file, ptrace, user-register, or ucontext consumers.

## Important APIs/Data Structures
Key macros/constants: `_SYS_UCONTEXT_H=1`, `REG_PSR=(0)`, `REG_PC=(1)`, `REG_nPC=(2)`, `REG_Y=(3)`, `REG_G1=(4)`, `REG_G2=(5)`, `REG_G3=(6)`, `REG_G4=(7)`, `REG_G5=(8)`, `REG_G6=(9)`, `REG_G7=(10). Data structures/types include int`, `greg_t`, `gwindows`, `fpu`, `ucontext`, `regs`, `rwindow`, `fq`, `fpq`.

## Control Flow
There is no runtime control flow in this header. Compile-time consumers include the constants, typedefs, structures, or inline assembly macros and rely on their binary layout matching the SPARC ABI.

## Dependencies
Includes `features.h`, `signal.h`.

## Integration Points
Consumed by public SPARC32-facing headers and by debuggers, core dump readers, signal/context code, and ptrace clients requiring exact register layouts.

## Risks
Register offsets, stack bias, and frame sizes are ABI-sensitive; small changes can silently break unwinding, signal return, or context switching. Trap numbers and syscall error polarity must match the running SPARC Linux ABI. Public binary layouts must stay synchronized with Linux/SPARC64 kernel UAPI and uClibc feature-test visibility rules. Context code intentionally omits some asynchronous/FPU state; using it outside synchronous switching assumptions can lose state.

## Test/Build Signals
Compile representative public headers that include this bits/sys header under the relevant feature-test macros. Run setjmp/longjmp and getcontext/makecontext/swapcontext tests that validate stack switching, linked contexts, and signal-mask preservation. ABI checks should compare structure sizes, offsets, constants, and syscall flag values against kernel headers for SPARC64/SPARC.
