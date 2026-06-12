# Research: sources/valgrind/coregrind/m_sigframe/sigframe-mips32-linux.c

## Purpose
This file implements MIPS32 Linux signal-frame handling for both traditional and RT signal frames. It stores kernel-style `sigcontext` data on the client stack, saves Valgrind shadow state privately, enters the handler using MIPS argument registers, and restores guest registers on sigreturn.

## Important APIs/Data Structures
The exported APIs are `VG_(sigframe_create)(...)` and `VG_(sigframe_destroy)(ThreadId tid, Bool isRT)`. The main helper is `setup_sigcontext2`.

`struct sigframe` contains O32 argument save space, padding, `vki_sigcontext`, signal mask, and `vg_sig_private`. `struct rt_sigframe` contains similar save space and padding, `vki_siginfo_t`, `vki_ucontext`, and private data. `vg_sig_private` stores magic, saved signal number, and MIPS32 VEX shadow states.

## Control Flow
Creation aligns the stack, chooses RT versus non-RT frame size based on `VKI_SA_SIGINFO`, validates stack memory, and fills the selected frame. RT delivery copies `siginfo`, initializes `ucontext`, calls `setup_sigcontext2`, stores `uc_sigmask`, and sets `a0`/`a1`/`a2` (`r4`/`r5`/`r6`) to `(signo, siginfo*, ucontext*)`. Non-RT delivery stores `sigcontext` and mask, then sets arguments to `(signo, 0, sigcontext*)`. Both paths set `$sp`/`r29` to the frame, `$t9`/`r25` and `PC` to the handler, and `$ra`/`r31` to a restorer or Valgrind trampoline.

Destruction locates the frame through guest `r29`, selects the right layout using `isRT`, validates magic, restores the mask for non-RT, copies GPRs, `PC`, `HI`, and `LO` from `sigcontext`, restores VEX shadows, emits stack death, and sends `post_deliver_signal`.

## Dependencies
The file depends on MIPS32 VKI signal structs, VEX MIPS32 guest fields, common stack extension, tool tracking, and MIPS32 trampoline substitutions.

## Integration Points
It bridges the MIPS O32 Linux signal ABI with Valgrind's signal core. The frame anchor is guest `r29`, not `VG_(get_SP)`, and handler entry depends on conventional MIPS registers including `$t9`.

## Risks
RT destruction does not restore `tst->sig_mask` from `uc_sigmask`, unlike MIPS64/nanoMIPS and the non-RT path. The private block stores shadow state but not full VEX state, so omitted architectural fields in `sigcontext` may not be preserved. Tool tracking covers writes but final stack death omits redzone adjustment.

## Test/Build Signals
This file builds under `VGP_mips32_linux`. Tests should cover RT and non-RT signal delivery, `SA_RESTORER`, handler edits to `sigcontext`, `HI`/`LO` restoration, frame anchoring via `r29`, signal-mask restoration differences, and corrupt private magic assertions.
