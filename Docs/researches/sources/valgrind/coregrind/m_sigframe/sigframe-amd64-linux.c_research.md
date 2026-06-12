# Research: sources/valgrind/coregrind/m_sigframe/sigframe-amd64-linux.c

## Purpose
This file implements signal-frame creation and destruction for `VGP_amd64_linux`. It builds a Linux `rt_sigframe` on the client stack, switches the guest AMD64 state to enter the handler with the Linux three-argument signal ABI, and restores guest state when Valgrind's substituted `rt_sigreturn` trampoline is reached.

## Important APIs/Data Structures
The exported APIs are `VG_(sigframe_create)(...)` and `VG_(sigframe_destroy)(ThreadId tid, Bool isRT)`. Important helpers are `synth_ucontext`, `build_vg_sigframe`, `build_rt_sigframe`, `restore_vg_sigframe`, `restore_sigcontext`, and `restore_rt_sigframe`.

`struct rt_sigframe` contains a return address, `vki_ucontext`, `vki_siginfo_t`, `_vki_fpstate`, and a private `struct vg_sigframe`. The private frame stores magic words, handler flags, the saved signal number, `VexGuestAMD64State` shadows, a full saved VEX state, and the saved signal mask.

## Control Flow
Frame creation aligns the stack to the AMD64 ABI, extends/tracks stack memory through `ML_(sf_maybe_extend_stack)`, writes the return trampoline or caller-provided restorer, copies `siginfo`, synthesizes a ucontext from guest registers, then appends Valgrind's private state. `VG_(sigframe_create)` sets guest `RSP`, `RIP`, and the handler arguments in `RDI`, `RSI`, and `RDX`.

Destruction asserts RT return, locates the frame at guest `RSP`, validates private magic words, restores signal masks and saved VEX/shadow state, then overlays integer registers and `RIP` from the user-visible `ucontext`. Finally it emits `die_mem_stack_signal` and `post_deliver_signal`.

## Dependencies
The file depends on Valgrind core basics, VKI Linux types, `ThreadState`, address-space and stack helpers, tool tracking, trampolines, and `priv_sigframe.h`. It uses LibVEX helpers for AMD64 flags and `VG_(amd64_linux_SUBST_FOR_rt_sigreturn)`.

## Integration Points
It integrates with Linux's RT signal ABI, core signal dispatch, VEX guest state, and tool memory/register tracking. The handler receives `(signo, siginfo*, ucontext*)`, matching `SA_SIGINFO` behavior. `siguc` contributes trap number and error code when available.

## Risks
The comments explicitly warn that FP/SSE sigcontext handling is incomplete: integer registers and flags are synthesized, but FP/SSE state is not saved/restored through the user context. Restoring the full private VEX state before applying integer ucontext changes can hide handler edits to non-integer state. Stack alignment and exact struct layout are ABI-sensitive because unwinding code may inspect the frame.

## Test/Build Signals
This code builds only under `VGP_amd64_linux`. Test signals include RT signal delivery, `SA_RESTORER`, SIGILL `si_addr` rewriting to guest `RIP`, handler edits to `ucontext` integer registers, corrupt private magic words, and tool events for stack allocation/deallocation.
