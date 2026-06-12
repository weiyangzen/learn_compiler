# Research: sources/valgrind/coregrind/m_sigframe/sigframe-amd64-freebsd.c

## Purpose
This file implements signal-frame delivery and return for `VGP_amd64_freebsd`. It creates a FreeBSD-shaped AMD64 signal frame that carries `siginfo`, `ucontext`, floating-point storage, and Valgrind-private state, then restores guest state when the FreeBSD sigreturn trampoline is invoked.

## Important APIs/Data Structures
The exported APIs are `VG_(sigframe_create)(...)` and `VG_(sigframe_destroy)(ThreadId tid)`. Helper functions include `synth_ucontext`, a local `extend`, `build_vg_sigframe`, `build_sigframe`, `restore_vg_sigframe`, `restore_sigcontext`, and `restore_sigframe`.

`struct sigframe` contains `retaddr`, `phandler`, `vki_ucontext`, `vki_siginfo_t`, `_vki_fpstate`, and `struct vg_sigframe`. The private frame stores `MAGIC_PI`, `MAGIC_E`, handler flags, saved signal number, AMD64 VEX shadows, a full VEX state snapshot, and saved signal mask.

## Control Flow
Creation reserves an ABI-aligned stack area, extends the stack with the local FreeBSD helper, writes the trampoline return address `VG_(amd64_freebsd_SUBST_FOR_sigreturn)`, copies `siginfo`, patches SIGILL `si_addr` to guest `RIP` when appropriate, synthesizes `ucontext`, and stores private Valgrind data. `VG_(sigframe_create)` updates guest `RSP`, sets `RIP` to the handler, and passes `(signo, siginfo*, ucontext*)` in `RDI`, `RSI`, and `RDX`.

Destruction reads the frame from guest `RSP`, validates both magic words, restores masks and saved VEX/shadow state, then restores integer registers and `RIP` from `uContext.uc_mcontext`. It reports signal-stack memory death and emits `post_deliver_signal`.

## Dependencies
The implementation uses FreeBSD VKI mcontext fields, Valgrind stack extension and address-space APIs, LibVEX AMD64 flag extraction, tool tracking, and trampoline symbols. Unlike the Linux variant, it has its own local `extend` helper rather than using `ML_(sf_maybe_extend_stack)`.

## Integration Points
This file bridges Valgrind's signal dispatcher with FreeBSD's AMD64 `ucontext`/`mcontext` ABI. It also feeds core tools with register writes and stack lifetime events, and interacts with FreeBSD-specific trampoline code for sigreturn interception.

## Risks
The local stack extension helper does not treat `SA_ONSTACK` specially in the same way as the common helper, so alternate-stack behavior depends on FreeBSD-specific assumptions. FP state is copied into/out of the FreeBSD mcontext storage but is not clearly synchronized with full VEX FP state. Exact frame layout, 16-byte alignment, and magic word placement are ABI- and unwinder-sensitive.

## Test/Build Signals
This code is active only for `VGP_amd64_freebsd`. Useful tests include normal and alternate stack signal delivery, handler argument correctness, SIGILL address translation, ucontext register edits, corrupt frame detection, and tracing output showing restored `RIP`.
