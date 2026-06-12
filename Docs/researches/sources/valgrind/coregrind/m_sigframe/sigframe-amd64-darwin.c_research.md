# Research: sources/valgrind/coregrind/m_sigframe/sigframe-amd64-darwin.c

## Purpose
This file implements synthetic signal frame creation and destruction for amd64 Darwin. It saves Valgrind guest state on the client stack, presents a plausible Darwin `siginfo` and `ucontext` to the client handler, and restores guest state when the handler returns through Valgrind's substituted sigreturn trampoline.

## Important APIs and Data Structures
The code is compiled only for `VGP_amd64_darwin`. `struct hacky_sigframe` is the synthetic frame layout: return address, guard zones, three VEX AMD64 guest-state copies, fake `siginfo`, fake `ucontext`, magic value, private signal number, saved signal mask, and an upper guard zone.

`VG_(sigframe_create)` constructs the frame and redirects execution to the client handler. `VG_(sigframe_destroy)` validates and removes the frame, restoring saved guest state. Local helpers `synthesize_ucontext` and `restore_from_ucontext` convert between `ThreadState` VEX AMD64 registers and Darwin ucontext machine state.

## Control Flow
`VG_(sigframe_create)` aligns the requested frame top, computes a frame address with AMD64 ABI stack alignment, asks `ML_(sf_maybe_extend_stack)` to ensure stack space is valid, clears the conservative parts of the frame, saves current VEX state and signal mask, writes a magic value, synthesizes fake context, copies `siginfo`, and then updates guest SP/IP. The return address points at `VG_(amd64_darwin_SUBST_FOR_sigreturn)`. Handler arguments are placed in AMD64 calling-convention registers: signal number in RDI, `siginfo` pointer in RSI, and `ucontext` pointer in RDX.

`VG_(sigframe_destroy)` finds the frame at `SP - 8`, checks the magic value and alignment, restores saved VEX state and shadows, then overlays any handler-modified general registers from `fake_ucontext`. It restores signal masks, marks the signal-frame stack memory dead for tools, and emits `post_deliver_signal`.

## Dependencies
The implementation depends on Darwin VKI signal/ucontext definitions, thread state, address-space stack extension, libc helpers, assertions, machine helpers for AMD64 flags, signal and tool tracking APIs, trampoline symbols, public signal-frame declarations, and the private stack-extension helper.

## Integration Points
Darwin signal delivery code calls `VG_(sigframe_create)` when delivering a signal to an amd64 client thread. The substituted sigreturn trampoline eventually calls `VG_(sigframe_destroy)`. Tool integration is through `VG_TRACK` events for register writes, frame memory writes, signal-frame death, and post-signal delivery.

## Risks
The frame layout is intentionally custom and ABI-sensitive. Incorrect stack alignment, register argument placement, ucontext fields, or return trampoline address would break signal handlers. The helper notes that FP/SSE parts of sigcontext are not filled, and `restore_from_ucontext` does not restore RFLAGS through an easy path. Guard zones are only partially cleared to avoid overwriting client red zones. Any Darwin ucontext layout change can invalidate the field assignments.

## Test and Build Signals
Build coverage requires an amd64 Darwin target. Runtime signals include delivery and return for one-argument and `SA_SIGINFO` handlers, alternate-stack signal handling, handlers that modify ucontext RIP/RSP/general registers, nested or repeated signals, trace output under `--trace-signals`, and tool-visible stack/register tracking without false invalid-memory reports.
