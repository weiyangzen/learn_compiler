# Research: sources/valgrind/coregrind/m_sigframe/sigframe-riscv64-linux.c

## Purpose
This file implements RISC-V 64-bit Linux signal-frame creation and destruction. It builds an RT signal frame, copies integer and floating-point guest state into a Linux ucontext, enters the handler with the RISC-V calling convention, and restores state from ucontext on return.

## Important APIs/Data Structures
The exported APIs are `VG_(sigframe_create)(...)` and `VG_(sigframe_destroy)(ThreadId tid, Bool isRT)`. Helpers are `synth_ucontext`, `build_vg_sigframe`, `build_rt_sigframe`, `restore_vg_sigframe`, `restore_ucontext`, and `restore_rt_sigframe`.

`struct rt_sigframe` contains `vki_siginfo`, `vki_ucontext`, and a small private `vg_sigframe` with two magic words plus saved signal number. Unlike many older ports, the private frame does not store a full VEX snapshot; state is transferred through the ucontext. Register-copy macros use `libvex_guest_offsets.h` offsets for tool tracking.

## Control Flow
Creation asserts that `SA_RESTORER` is unused, reserves a 16-byte-aligned RT frame, validates stack memory, copies `siginfo`, patches SIGILL address to `VG_(get_IP)`, synthesizes ucontext, and writes private magic data. It sets `SP`, `a0`/`x10` to the signal number, `a1`/`x11` to `siginfo`, `a2`/`x12` to ucontext, `ra`/`x1` to `VG_(riscv64_linux_SUBST_FOR_rt_sigreturn)`, and `pc` to the handler.

Destruction asserts RT return, reads the frame at current `SP`, validates magic, restores signal masks, copies all integer registers and all FP registers plus `fcsr` from the ucontext into VEX state, reports signal-stack death, and emits `post_deliver_signal`.

## Dependencies
The file depends on RISC-V Linux VKI context structs, VEX guest offsets, core signal and stack helpers, tool tracking, and the RISC-V Linux rt-sigreturn trampoline.

## Integration Points
It is the RISC-V Linux ABI bridge for Valgrind signal handling. It has strong integration with tool state tracking because register-to-memory and memory-to-register copies are explicitly reported for each register.

## Risks
Because no full VEX private snapshot is kept, correctness depends on the ucontext containing every guest state component that must survive a signal. The file intentionally rejects non-RT return paths and client restorer pointers. If Linux expands RISC-V context extensions, this implementation may need updates to preserve additional architectural state.

## Test/Build Signals
This code builds under `VGP_riscv64_linux`. Useful tests include RT signal entry, handler modifications to integer and FP registers in ucontext, `fcsr` restoration, SIGILL address correction, rejection of non-RT destroy, and tool-definedness propagation via copy tracking.
