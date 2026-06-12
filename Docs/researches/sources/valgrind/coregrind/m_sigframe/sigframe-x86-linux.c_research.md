# Research: sources/valgrind/coregrind/m_sigframe/sigframe-x86-linux.c

## Purpose
This file implements 32-bit x86 Linux signal-frame creation and destruction. It supports both legacy one-argument signal frames and RT/`SA_SIGINFO` frames, presents kernel-compatible `sigcontext`/`ucontext` data to handlers, and restores guest x86 state when Valgrind catches sigreturn.

## Important APIs/Data Structures
The exported APIs are `VG_(sigframe_create)(...)` and `VG_(sigframe_destroy)(ThreadId tid, Bool isRT)`. Helpers include `synth_ucontext`, `build_vg_sigframe`, `build_sigframe`, `build_rt_sigframe`, `restore_vg_sigframe`, `restore_sigcontext`, `restore_sigframe`, and `restore_rt_sigframe`.

`struct sigframe` holds return address, signal number, `vki_sigcontext`, `_vki_fpstate`, and private Valgrind state. `struct rt_sigframe` adds pointers to `siginfo` and `ucontext`, inline `vki_siginfo_t`, `vki_ucontext`, FP state, and private state. `struct vg_sigframe` stores magic words, handler flags, saved signal number, full/shadow `VexGuestX86State`, and signal mask.

## Control Flow
Creation chooses RT versus non-RT based on `VKI_SA_SIGINFO`, aligns the stack, extends/tracks it through `ML_(sf_maybe_extend_stack)`, writes retaddr/restorer information, synthesizes context from guest registers, and records private state. RT frames pass `(signo, siginfo*, ucontext*)`; non-RT frames pass only the signal number through the stack layout. `VG_(sigframe_create)` sets guest `ESP` and `EIP` to enter the handler.

Destruction uses `isRT` to select the frame layout at guest `ESP`, validates private magic, restores masks and VEX/shadow state, then restores integer registers, segment selectors, and `EIP` from the relevant context. It emits stack death and `post_deliver_signal`.

## Dependencies
The file depends on Linux VKI signal structs, x86 VEX guest state, LibVEX eflags helpers, core stack extension, tool tracking, and `VG_(x86_linux_SUBST_FOR_sigreturn)`/`VG_(x86_linux_SUBST_FOR_rt_sigreturn)` trampoline symbols.

## Integration Points
It is the x86 Linux ABI adapter for Valgrind's core signal delivery path. It must coordinate with kernel-compatible layout expectations, stack unwinding behavior, client-supplied `SA_RESTORER`, and tool-visible memory/register events.

## Risks
Large blocks of FP/SSE conversion code are disabled, and comments state FP/SSE sigcontexting is incomplete. User changes to FP/SSE state in a signal handler are therefore not honored as a real kernel would. The two frame formats increase branch coverage requirements, and wrong `isRT` classification on return would decode the wrong layout.

## Test/Build Signals
This code builds only under `VGP_x86_linux`. Tests should cover non-RT and RT signals, `SA_RESTORER`, SIGILL `si_addr` correction to guest `EIP`, segment register restoration, handler-modified ucontext integer registers, corrupt magic handling, and tool stack lifetime tracking.
