# Research: sources/valgrind/coregrind/m_sigframe/sigframe-arm64-linux.c

## Purpose
This file implements AArch64 Linux signal-frame delivery and return. It always uses RT-style signal handling, stores a `siginfo` plus `ucontext`, saves private ARM64 VEX state, and restores at least integer register state from the ucontext on return.

## Important APIs/Data Structures
The exported APIs are `VG_(sigframe_create)(...)` and `VG_(sigframe_destroy)(ThreadId tid, Bool isRT)`. Helpers are `synth_ucontext` and `build_sigframe`.

`struct vg_sig_private` stores a magic word, saved signal number, full `VexGuestARM64State`, and two shadow states. `struct sigframe` holds `vki_ucontext`, retcode space, and private data. `struct rt_sigframe` contains `vki_siginfo_t` plus `struct sigframe`.

## Control Flow
Creation reserves a 16-byte-aligned `rt_sigframe`, validates the stack with `ML_(sf_maybe_extend_stack)`, copies `siginfo`, patches SIGILL address to guest `PC`, builds the nested ucontext, and stores private VEX/shadow state. It then sets guest `SP`, argument registers `X0`/`X1`/`X2`, link register `X30` to either a restorer or `VG_(arm64_linux_SUBST_FOR_rt_sigreturn)`, and `PC` to the handler.

Destruction treats `isRT` as the flag controlling whether to overlay ucontext changes. It locates the frame at `XSP`, validates the private magic word, restores masks, restores full saved VEX/shadow state, and if RT then copies `X0`-`X30`, `XSP`, and `PC` from `uc_mcontext`.

## Dependencies
The file depends on ARM64 Linux VKI signal structures, `VexGuestARM64State`, common stack extension, tool tracking, and ARM64 Linux trampoline substitutions.

## Integration Points
It is the ARM64 Linux adapter between Valgrind's signal dispatch and Linux `rt_sigreturn`. It sets up the standard `SA_SIGINFO` handler calling convention regardless of requested mode and exposes a ucontext for handler-driven integer state changes.

## Risks
The header comment explicitly states that FP/vector and non-integer state modifications in the handler are ignored on return. `synth_ucontext` sets `pstate` to zero and does not preserve trap/error details. The file ending comment names `VGP_arm_linux` even though the guard is `VGP_arm64_linux`, which is harmless for compilation but a maintenance smell.

## Test/Build Signals
This code builds only under `VGP_arm64_linux`. Useful tests include RT delivery, restorer selection, SIGILL address correction, handler edits to `uc_mcontext.regs`, stack alignment, signal-mask restoration, and tool-visible register writes for `X0`-`X2`, `X30`, and `PC`.
