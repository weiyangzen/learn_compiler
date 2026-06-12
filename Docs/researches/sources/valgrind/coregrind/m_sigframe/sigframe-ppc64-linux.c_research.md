# Research: sources/valgrind/coregrind/m_sigframe/sigframe-ppc64-linux.c

## Purpose
This file implements PowerPC 64-bit Linux signal-frame handling for big- and little-endian PPC64 targets. It uses RT frames for all signal delivery, creates Linux-compatible ucontext/siginfo data, handles PPC64 function-descriptor differences, and restores guest state on return.

## Important APIs/Data Structures
The exported APIs are `VG_(sigframe_create)(...)` and `VG_(sigframe_destroy)(ThreadId tid, Bool isRT)`. The file uses macros `SET_SIGNAL_LR` and `SET_SIGNAL_GPR` to update guest registers with tool notifications.

`struct rt_sigframe` contains `vki_ucontext`, trampoline words, pointers to `siginfo` and ucontext, inline `vki_siginfo_t`, private `vg_sig_private`, and ABI padding. `vg_sig_private` stores magic, saved signal number, alignment padding, and PPC64 VEX shadow states.

## Control Flow
Creation aligns the stack, allocates an RT frame, validates stack memory, clears the frame, sets siginfo/ucontext pointers, writes the PowerPC stack backchain, copies `siginfo`, fills ucontext and general register mcontext fields, writes CR/XER/LR/CTR/NIP, invalidates trampoline storage, and sets LR to `VG_(ppc64_linux_SUBST_FOR_rt_sigreturn)`. It sets handler arguments in `GPR3`-`GPR6`, updates stack pointer in `GPR1`, and sets the handler entry. On big-endian PPC64 it treats `handler` as a function descriptor and loads TOC into `GPR2`; on little-endian it uses the handler address directly and sets `GPR12`.

Destruction reads the frame from `GPR1`, validates alignment and private magic, restores signal masks, restores all GPRs and `CIA`, restores CR/LR/CTR/XER, restores shadows, reports stack death, and emits `post_deliver_signal`.

## Dependencies
The file depends on PPC64 Linux VKI structures, LibVEX PPC64 CR/XER helpers, core stack extension, tool tracking, trampoline substitution, and translation invalidation through `VG_(discard_translations)`.

## Integration Points
It integrates Valgrind signal delivery with PPC64 Linux RT signal ABI, PowerPC backchain conventions, and big-endian function descriptors. Tool integration is handled through explicit register write notifications for handler entry state.

## Risks
FP and vector register state is marked as not implemented. The code intentionally avoids executable on-stack trampoline code, relying on Valgrind trampoline substitutes; stale translations around trampoline padding must be discarded. Endianness-specific handler setup is easy to regress because BE and LE use different ABI conventions.

## Test/Build Signals
This file builds for `VGP_ppc64be_linux` and `VGP_ppc64le_linux`. Tests should cover BE function-descriptor handler entry, LE direct handler entry, RT delivery, CR/XER/LR/CTR restoration, signal-mask restoration, non-executable stack behavior, and alternate-stack backchain assumptions.
