# Research: sources/valgrind/coregrind/m_sigframe/sigframe-ppc32-linux.c

## Purpose
This file implements PowerPC 32-bit Linux signal-frame handling. It supports non-RT and RT signal frames, writes Linux-style `mcontext` records, sets handler arguments and link register, and restores guest PowerPC state when Valgrind intercepts sigreturn.

## Important APIs/Data Structures
The exported APIs are `VG_(sigframe_create)(...)` and `VG_(sigframe_destroy)(ThreadId tid, Bool isRT)`. The main helper `stack_mcontext` serializes guest registers into `vki_mcontext` and sets the correct sigreturn trampoline.

`struct nonrt_sigframe` contains gap space, `vki_sigcontext`, `vki_mcontext`, private data, and ABI gap padding. `struct rt_sigframe` contains gap space, `vki_siginfo_t`, `vki_ucontext`, private data, and padding. `vg_sig_private` stores magic, saved signal number, and PPC32 VEX shadow states.

## Control Flow
Creation aligns the stack to 16 bytes, selects frame size by `SA_SIGINFO`, validates stack memory, writes the stack backchain, computes the fault address, and fills either RT siginfo/ucontext or non-RT sigcontext. `stack_mcontext` writes GPRs, NIP, MSR, CTR, LR, XER, CR, DAR, and related fields; it invalidates on-stack trampoline padding and sets LR to Valgrind's sigreturn substitute. Creation then stores private data, sets `GPR1` to the frame, `GPR3` to the signal number, additional arguments based on frame type, and `CIA` to the handler.

Destruction locates the frame at `GPR1`, validates magic, restores masks from the relevant frame, restores all GPRs and `CIA` from mcontext, restores CR/LR/CTR/XER via LibVEX helpers, restores VEX shadows, reports stack memory death, and emits `post_deliver_signal`.

## Dependencies
The file depends on PPC32 Linux VKI context layout, LibVEX CR/XER helpers, core stack extension, tool tracking, trampoline symbols, and translation invalidation via `VG_(discard_translations)`.

## Integration Points
It is the PPC32 Linux ABI adapter for Valgrind signal delivery. It coordinates Linux mcontext expectations, Valgrind trampoline interception, PowerPC backchain conventions, and tool register write notifications through `SET_SIGNAL_GPR`/`SET_SIGNAL_LR`.

## Risks
FP and vector register handling is explicitly omitted. Large commented-out legacy x86-derived sections increase maintenance noise. Stack death tracking uses `sp, frame_size` without the redzone expansion used in some other ports. ABI correctness depends on gap sizes and exact mcontext field offsets.

## Test/Build Signals
This file builds under `VGP_ppc32_linux`. Tests should cover RT/non-RT delivery, modified mcontext GPR/CIA/CR/XER/LR/CTR, signal mask restoration, fault address for SIGILL, non-executable stack return through trampolines, and backchain behavior on alternate stacks.
