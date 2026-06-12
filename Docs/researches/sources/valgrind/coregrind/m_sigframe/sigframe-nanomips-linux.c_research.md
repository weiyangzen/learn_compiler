# Research: sources/valgrind/coregrind/m_sigframe/sigframe-nanomips-linux.c

## Purpose
This file implements nanoMIPS Linux RT signal-frame creation and destruction. It creates a `siginfo` plus `ucontext` stack frame, saves Valgrind shadow state, enters the handler with nanoMIPS/MIPS-style argument registers, and restores register state on RT sigreturn.

## Important APIs/Data Structures
The exported APIs are `VG_(sigframe_create)(...)` and `VG_(sigframe_destroy)(ThreadId tid, Bool isRT)`. The helper `setup_sigcontext2` writes the guest MIPS32 register set into a `vki_sigcontext`.

`struct rt_sigframe` contains argument save space, padding, `vki_siginfo_t`, `vki_ucontext`, and `vg_sig_private`. The private block stores a magic word, saved signal number, and MIPS32 VEX shadow states.

## Control Flow
Creation allocates a 16-byte-aligned RT frame, validates stack memory, copies `siginfo`, initializes ucontext fields, calls `setup_sigcontext2`, and stores the current signal mask. It sets `r4`, `r5`, and `r6` to `(signo, siginfo*, ucontext*)`, anchors the frame in `r29`, sets `r25` and `PC` to the handler, and sets `r31` to either a supplied restorer or `VG_(nanomips_linux_SUBST_FOR_rt_sigreturn)`. It then writes private magic, signal number, and shadow state.

Destruction asserts RT return, obtains the frame from guest `r29`, validates private magic, restores masks from ucontext, copies GPRs and `PC` from `uc_mcontext`, restores VEX shadows, reports signal-stack death, and emits `post_deliver_signal`.

## Dependencies
The file depends on nanoMIPS build guard `VGP_nanomips_linux`, MIPS32-style VKI context structures, VEX MIPS32 guest state, common stack extension, tool tracking, and the nanoMIPS rt-sigreturn trampoline.

## Integration Points
It adapts Valgrind's signal core to nanoMIPS Linux's RT signal ABI. Its implementation parallels the MIPS32/MIPS64 files but deliberately supports only RT frames and handler argument passing through `r4`-`r6`.

## Risks
Only RT signals are supported on return, enforced by `vg_assert(isRT)`. The private frame saves shadows but not full VEX state, so correctness depends on `vki_sigcontext` coverage. `HI`/`LO` are not restored here, unlike the MIPS32/MIPS64 files, which may reflect nanoMIPS ABI differences or an omission. Stack death tracking lacks redzone adjustment.

## Test/Build Signals
This code builds under `VGP_nanomips_linux`. Tests should cover RT signal entry/return, handler-edited ucontext GPRs and PC, `SA_RESTORER`, frame alignment, signal-mask restoration, and assertion behavior for non-RT returns.
