# Research: sources/valgrind/coregrind/m_sigframe/sigframe-arm64-freebsd.c

## Purpose
This file implements AArch64 FreeBSD signal-frame creation and destruction. It creates a FreeBSD `ucontext`/`mcontext`-based frame with inline `siginfo`, stores Valgrind-private state, enters the handler using AArch64 argument registers, and restores guest state on sigreturn.

## Important APIs/Data Structures
The exported APIs are `VG_(sigframe_create)(...)` and `VG_(sigframe_destroy)(ThreadId tid)`. Helpers include `synth_ucontext`, local `extend`, `build_vg_sigframe`, `build_sigframe`, `restore_vg_sigframe`, `restore_sigcontext`, and `restore_sigframe`.

`struct sigframe` contains `vki_ucontext`, `vki_siginfo_t`, and private `vg_sigframe`. The private frame stores `MAGIC_PI`, `MAGIC_E`, handler flags, saved signal number, ARM64 VEX shadows, a full VEX state snapshot, and saved signal mask.

## Control Flow
Creation aligns the stack, extends it with the local helper, copies `siginfo`, patches SIGILL `si_addr` to guest `PC`, synthesizes a FreeBSD ARM64 mcontext from guest `X0`-`X29`, `LR`, `SP`, `ELR`, and NZCV-derived status, then records private state. `VG_(sigframe_create)` sets guest `SP`, `PC`, `X0`, `X1`, `X2`, and `X30` to invoke the handler and return through `VG_(arm64_freebsd_SUBST_FOR_sigreturn)`.

Destruction locates the frame at `XSP`, validates private magic words, restores masks and the private VEX/shadow snapshot, then overlays `X0`-`X29`, `X30`, and `PC` from the ucontext mcontext. It reports signal-stack memory death and `post_deliver_signal`.

## Dependencies
The implementation depends on FreeBSD VKI ARM64 context layout, LibVEX NZCV extraction, Valgrind address-space and stack extension APIs, tool tracking, and FreeBSD ARM64 trampoline substitution.

## Integration Points
It connects Valgrind's core signal machinery to FreeBSD's ARM64 signal ABI. The generated frame must match what user handlers and unwinders expect, while Valgrind's private tail preserves data needed for tool and scheduler correctness.

## Risks
The local `extend` helper does not distinguish alternate signal stacks from extensible stacks. `restore_sigcontext` restores PC and LR but not `XSP` from `gp_sp`, so stack-pointer edits in ucontext may not be fully honored. Floating/vector state is not explicitly managed in this file.

## Test/Build Signals
This code builds under `VGP_arm64_freebsd`. Tests should cover handler argument registers, SIGILL address translation, corrupted magic-word handling, ucontext edits to general registers and PC, signal-mask restoration, stack alignment, and alternate-stack signal delivery.
