# Research: sources/valgrind/coregrind/m_sigframe/sigframe-mips64-linux.c

## Purpose
This file implements MIPS64 Linux signal-frame handling. It uses an RT signal frame for delivery, initializes Linux ucontext and siginfo data, sets MIPS handler registers, and restores guest integer state and shadows on sigreturn.

## Important APIs/Data Structures
The exported APIs are `VG_(sigframe_create)(...)` and `VG_(sigframe_destroy)(ThreadId tid, Bool isRT)`. The helper `setup_sigcontext` writes the guest register snapshot into `vki_sigcontext`.

`struct rt_sigframe` contains argument save space, padding, `vki_siginfo_t`, `vki_ucontext`, and `vg_sig_private`. `vg_sig_private` stores magic, saved signal number, and MIPS64 VEX shadows. A non-RT `struct sigframe` is defined but creation always allocates `struct rt_sigframe`.

## Control Flow
Creation aligns the top of stack to 16 bytes, allocates an RT frame, validates stack memory, copies `siginfo`, initializes common ucontext fields, calls `setup_sigcontext`, and stores `uc_sigmask`. It sets `r4`, `r5`, and `r6` to `(signo, siginfo*, ucontext*)`, sets `r29` to the frame, sets `r25` and `PC` to the handler, and chooses `r31` from `SA_RESTORER` or `VG_(mips64_linux_SUBST_FOR_rt_sigreturn)`.

Destruction reads the frame from guest `r29`, restores the signal mask from `uc_sigmask`, validates private magic, restores GPRs, `PC`, `HI`, and `LO` from `uc_mcontext`, restores shadow states, reports stack memory death, and emits `post_deliver_signal`.

## Dependencies
The file depends on MIPS64 Linux VKI signal/ucontext types, VEX MIPS64 guest state, common stack extension, tool tracking, and the MIPS64 rt-sigreturn trampoline.

## Integration Points
It is the MIPS64 Linux ABI adapter for Valgrind signal delivery. It coordinates MIPS calling convention registers, the frame pointer in `r29`, Valgrind trampoline interception, and tool stack/register notifications.

## Risks
Although a non-RT frame type is declared, the implementation always creates and destroys RT frames, so `isRT` is not asserted or used to select a layout. The private state does not include full VEX state, and the code restores only the fields present in `sigcontext`. Stack death tracking uses the frame address and size without redzone adjustment.

## Test/Build Signals
This code builds under `VGP_mips64_linux`. Useful tests include RT handler argument setup, `SA_RESTORER`, `uc_sigmask` restoration, handler edits to GPR/PC/HI/LO in ucontext, frame alignment, and trampoline return through `r31`.
