# Research: sources/valgrind/coregrind/m_sigframe/sigframe-x86-freebsd.c

## Purpose
This file implements 32-bit x86 FreeBSD signal-frame delivery and return. It builds a FreeBSD-compatible stack frame that can represent both traditional and `SA_SIGINFO` handlers, sets up x86 handler arguments in registers, and restores guest state on FreeBSD sigreturn.

## Important APIs/Data Structures
The exported APIs are `VG_(sigframe_create)(...)` and `VG_(sigframe_destroy)(ThreadId tid)`. Important helpers are `synth_ucontext`, a local `extend`, `build_vg_sigframe`, `build_sigframe`, `restore_vg_sigframe`, `restore_sigcontext`, and `restore_sigframe`.

`struct sigframe` includes `retaddr`, `sigNo`, `psigInfo`, `puContext`, `addr`, `phandler`, `vki_ucontext`, `vki_siginfo_t`, `_vki_fpstate`, and private `vg_sigframe`. The private state stores magic words, handler flags, saved signal number, X86 VEX shadows, a full VEX snapshot, and saved mask.

## Control Flow
Creation aligns the stack with a compiler-sensitive adjustment for Clang, extends the stack, writes the FreeBSD sigreturn trampoline, chooses `psigInfo` as either a siginfo pointer or signal code depending on `SA_SIGINFO`, copies `siginfo`, synthesizes a ucontext, patches SIGILL `si_addr`, and records private state. `VG_(sigframe_create)` updates guest `ESP`, `EIP`, and passes `(signo, siginfo*, ucontext*)` in `EDI`, `ESI`, and `EDX`.

Destruction starts from guest `ESP`, adds 8 to account for argument/return stack cleanup performed by `sigreturn(2)`, validates the frame, restores masks and private VEX state, then overlays general registers, segment selectors, and `EIP` from `uContext.uc_mcontext`.

## Dependencies
The implementation uses FreeBSD VKI context types, local stack extension via Valgrind address-space APIs, LibVEX x86 flag extraction, tool tracking, and `VG_(x86_freebsd_SUBST_FOR_sigreturn)`.

## Integration Points
It integrates the Valgrind signal dispatcher with FreeBSD's i386 signal ABI and tool notification system. The explicit `ESP += 8` in destroy is a key coupling to the FreeBSD sigreturn calling convention.

## Risks
Stack layout is fragile: the file contains comments describing libc expectations and has a Clang-specific alignment branch. The local extension helper lacks the common alternate-stack branch. FP state is copied into mcontext storage but not deeply reconciled with VEX FP state. If the sigreturn stack adjustment changes, destroy will locate the wrong frame.

## Test/Build Signals
This code builds only for `VGP_x86_freebsd`. Tests should exercise `SA_SIGINFO` and non-`SA_SIGINFO`, stack alignment with supported compilers, signal returns through the trampoline, SIGILL address repair, modified ucontext integer/segment registers, and corrupted magic-word behavior.
