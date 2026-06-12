# Research: sources/valgrind/coregrind/m_sigframe/sigframe-arm-linux.c

## Purpose
This file implements ARM Linux signal-frame creation and destruction. It builds either a non-RT frame or an RT frame containing `siginfo`, saves a private copy of ARM VEX state, enters the handler with ARM register arguments, and restores state on sigreturn.

## Important APIs/Data Structures
The exported APIs are `VG_(sigframe_create)(...)` and `VG_(sigframe_destroy)(ThreadId tid, Bool isRT)`. Helpers include `synth_ucontext` and `build_sigframe`.

`struct vg_sig_private` stores a magic word, saved signal number, full `VexGuestARMState`, and both shadow states. `struct sigframe` contains `vki_ucontext`, two-word retcode space, and the private block. `struct rt_sigframe` prefixes `vki_siginfo_t` before the base signal frame.

## Control Flow
Creation computes the frame size based on `VKI_SA_SIGINFO`, aligns the stack to 16 bytes, asks `ML_(sf_maybe_extend_stack)` to validate it, and then writes the selected frame. RT delivery copies `siginfo`, patches SIGILL fault address to guest IP, builds the nested signal frame, and sets `R1`/`R2` to the `siginfo` and ucontext addresses. Both paths set `SP`, `R0` to the signal number, `LR` to either a provided restorer or Valgrind's ARM sigreturn trampoline, and `R15T` to the handler. ITSTATE is cleared before handler entry.

Destruction locates the frame at guest `R13`, validates the magic word, restores the signal mask from the frame, restores the private full VEX/shadow state, and for RT returns overlays integer registers, stack pointer, link register, and PC from the ucontext. If the handler changed the PC, ITSTATE is cleared.

## Dependencies
The implementation depends on ARM VKI `sigcontext`, VEX ARM guest fields, common stack extension/tracking, tool tracking, and `VG_(arm_linux_SUBST_FOR_sigreturn)`/`VG_(arm_linux_SUBST_FOR_rt_sigreturn)`.

## Integration Points
It integrates the ARM Linux signal ABI with Valgrind's core signal dispatcher. Handler arguments are passed through ARM registers, and return is routed through Valgrind trampoline substitutions. The ucontext exposes client-editable integer state.

## Risks
The file comments state that restoring full private VEX state first means handler modifications to FP/vector or other non-R0-to-R15 state are ignored. Non-RT destruction does not overlay integer changes from ucontext, while RT destruction does. On stack-extension failure, creation calls `I_die_here`, marked as incorrect behavior.

## Test/Build Signals
This file builds under `VGP_arm_linux`. Tests should include RT and non-RT signals, `SA_RESTORER`, SIGILL address patching, ITSTATE clearing after handler entry and changed PC, ucontext integer edits, and stack-extension failure behavior.
