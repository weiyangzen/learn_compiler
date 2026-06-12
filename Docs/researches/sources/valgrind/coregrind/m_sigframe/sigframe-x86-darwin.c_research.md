# Research: sources/valgrind/coregrind/m_sigframe/sigframe-x86-darwin.c

## Purpose
This file implements x86 Darwin signal delivery using a Valgrind-owned synthetic frame rather than an exact Darwin kernel frame. It saves VEX state, presents a plausible `siginfo` and `ucontext` to the handler, and restores state from that frame when Valgrind's Darwin sigreturn substitute is reached.

## Important APIs/Data Structures
The exported APIs are `VG_(sigframe_create)(...)` and `VG_(sigframe_destroy)(ThreadId tid, Bool isRT)`. Helpers are `synthesize_ucontext` and `restore_from_ucontext`.

`struct hacky_sigframe` starts with a call-like return address and three handler arguments, reserves lower and upper guard zones, stores full/shadow `VexGuestX86State`, inline fake `siginfo` and `ucontext`, a magic word, saved signal number, and saved signal mask.

## Control Flow
Creation aligns the incoming stack, subtracts a fixed-size synthetic frame, extends/tracks stack memory through `ML_(sf_maybe_extend_stack)`, clears the frame except for the upper guard zone, stores VEX/shadow state and mask, synthesizes ucontext from guest integer registers and eflags, and copies `siginfo`. It sets guest `ESP`, `EIP`, and writes the stack return address plus `(signo, siginfo*, ucontext*)` arguments.

Destruction obtains current guest `ESP`, subtracts 4 because the handler return popped the synthetic return address, asserts the magic word and alignment, restores full VEX/shadow state, overlays integer state from fake ucontext, restores masks, reports stack death, and emits `post_deliver_signal`.

## Dependencies
The file uses Darwin VKI ucontext layout, x86 VEX state, common stack tracking, tool events, and `VG_(x86_darwin_SUBST_FOR_sigreturn)`. It also relies on `VG_(set_SP)` and `VG_(set_IP)` instead of direct guest field writes for key registers.

## Integration Points
This is the Darwin x86 adapter for Valgrind's signal core. It intentionally normalizes all handlers to a three-argument call; one-argument handlers ignore the extra values under the x86 calling convention. The fake ucontext allows handlers to inspect and modify integer state before returning.

## Risks
Because the frame layout is explicitly “hacky” and Valgrind-chosen, ABI compatibility relies on handler calling convention rather than kernel-exact layout. FP/SSE state is not represented in the ucontext. Corruption handling uses assertions rather than synthesizing a client fault, so behavior differs from Linux/FreeBSD variants.

## Test/Build Signals
This file is active under `VGP_x86_darwin`. Useful tests include one-argument and three-argument handlers, handler edits to fake ucontext integer registers, stack alignment assertions, alternate-stack delivery through the common helper, and trace output showing next `EIP`/`ESP`.
