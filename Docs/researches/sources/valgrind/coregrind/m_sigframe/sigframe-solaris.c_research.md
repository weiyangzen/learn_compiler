# Research: sources/valgrind/coregrind/m_sigframe/sigframe-solaris.c

## Purpose
This file implements signal-frame creation and signal-return notification for x86 and amd64 Solaris. Unlike most platform files, Solaris signal return is modeled through saved/restored ucontexts and `setcontext()`, so `VG_(sigframe_destroy)` is intentionally unused.

## Important APIs/Data Structures
The exported APIs are `VG_(sigframe_create)(...)`, `VG_(sigframe_destroy)(ThreadId tid, Bool isRT)`, and `VG_(sigframe_return)(ThreadId tid, const vki_ucontext_t *uc)`.

The frame type is `vki_sigframe_t`, provided by VKI. It contains a return address slot, saved `ucontext`, `siginfo`, and handler argument slots. The implementation uses `VKI_UC_SIGNO`/`VKI_UC_SIGNO_CONST` to store and later validate the delivered signal number inside an unused ucontext slot.

## Control Flow
Creation computes a 16-byte-aligned frame address, validates stack memory through `ML_(sf_maybe_extend_stack)`, stores a bogus return address, saves current context with `VG_(save_context)`, copies and adjusts `siginfo`, records a checked signal-number cookie in the ucontext, and updates `tst->os_state.oldcontext`. If an incoming `siguc` exists, ERR and TRAPNO are copied into the saved mcontext. It then writes handler arguments; x86 uses stack slots while amd64 writes `RDI`, `RSI`, and `RDX`. Finally it sets guest SP and IP and, for alternate stacks, may copy current altstack state to `ustack`.

`VG_(sigframe_destroy)` asserts because Solaris does not use the normal sigreturn destruction path. `VG_(sigframe_return)` checks the signal-number cookie in a restored ucontext and emits `post_deliver_signal` when the context corresponds to a signal return.

## Dependencies
The file depends on Solaris VKI signal/ucontext definitions, core context save/restore support, system-wrapper access to `sigaltstack`, stack extension, tool tracking, and x86/amd64 VEX state for handler argument registers.

## Integration Points
It integrates with `VG_(save_context)`, `VG_(restore_context)`, Solaris `setcontext()` semantics, signal-altstack bookkeeping, and Valgrind's tool signal-delivery notifications. It also normalizes handler invocation to a three-argument frame.

## Risks
The comments note Solaris `si_addr` behavior is inconsistent with documentation, so the implementation follows POSIX where possible and propagates other kernel values. Stack lifetime is not reported in `VG_(sigframe_return)` because `restore_context` already emits a general stack-death event; alternate-stack returns may miss that event. The signal-number cookie relies on unused ucontext space remaining available.

## Test/Build Signals
This file builds under `VGP_x86_solaris` or `VGP_amd64_solaris`. Tests should cover signal delivery with and without `SA_SIGINFO`, `setcontext()`-based returns, SIGSEGV code translation, SIGILL/SIGFPE/SIGTRAP address adjustment, SIGPROF `si_faddr`, amd64 register arguments, and altstack `ustack` updates.
