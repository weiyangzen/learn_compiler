# Research: sources/valgrind/coregrind/m_sigframe/sigframe-s390x-linux.c

## Purpose
This file implements s390x Linux signal-frame creation and destruction. It supports both non-RT and RT frames, saves a broad register set into Linux signal-register structures, routes handler returns through Valgrind trampoline substitutes, and restores guest state on sigreturn.

## Important APIs/Data Structures
The exported APIs are `VG_(sigframe_create)(...)` and `VG_(sigframe_destroy)(ThreadId tid, Bool isRT)`. Helpers include `save_sigregs`, `restore_sigregs`, `build_vg_sigframe`, `build_sigframe`, `build_rt_sigframe`, `restore_vg_sigframe`, `restore_sigframe`, and `restore_rt_sigframe`.

`struct sigframe` includes a callee-used stack area, `vki_sigcontext`, `_vki_sigregs`, signal number, retcode bytes, and private `vg_sigframe`. `struct rt_sigframe` contains callee stack, retcode, `vki_siginfo`, `vki_ucontext`, and private state. `vg_sigframe` stores magic words, flags, signal number, full/shadow `VexGuestS390XState`, and mask.

## Control Flow
Creation selects RT or non-RT by `SA_SIGINFO`, validates stack memory, saves registers into `_vki_sigregs`, writes retcode bytes for sigreturn or rt_sigreturn unless `SA_RESTORER` supplies a restorer, sets handler argument registers (`r2`, `r3`, and for RT `r4`), stores the caller backchain, and appends private Valgrind state. `VG_(sigframe_create)` updates `SP`, sets instruction address `IA` to the handler, and clears `guest_counter`.

Destruction locates the frame at guest `SP`, selects layout by `isRT`, validates magic, restores masks and private VEX/shadow state, then restores registers from `sigcontext`/ucontext. It reports stack death with redzone coverage and emits `post_deliver_signal`.

## Dependencies
The implementation depends on s390x VKI signal structs and syscall numbers, VEX S390X guest state, common stack extension, tool tracking, and s390x trampoline substitutions.

## Integration Points
It links s390x Linux signal ABI details with Valgrind's scheduler and tools. It handles GPRs, access registers, FP registers, FPC, and PSW address, and uses `SET_SIGNAL_GPR` to keep tool register-definedness in sync.

## Risks
The PSW mask stored by `save_sigregs` is a “sane dummy mask”, so full processor status fidelity is limited. Comments note missing trap/protection-address setup for non-RT handler arguments. Retcode bytes are filled even though Valgrind expects returns through trampolines, so accidental jumps to on-stack code are intentionally invalid or fragile.

## Test/Build Signals
This file is compiled under `VGA_s390x`. Tests should cover RT and non-RT signals, `SA_RESTORER`, GPR/access/FP restoration, guest counter reset, backchain setup, corrupted magic failure, and stack lifetime events with redzone size.
