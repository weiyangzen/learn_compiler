# Research: sources/valgrind/coregrind/m_dispatch/dispatch-arm64-freebsd.S

## Purpose
This file is the AArch64 FreeBSD dispatcher for Valgrind. It saves callee-visible host state, enters translated code, handles code-cache continuation exits, checks floating-point control invariants, and performs inline fast-cache lookup for indirect branches.

## Important APIs/Data Structures
- Entry: `VG_(disp_run_translations)(UWord *two_words, void *guest_state, Addr host_addr)`.
- Continuation labels: slow chain, fast chain, indirect jump, assisted exit, and event-check failure.
- Guest-state pointer is kept in an AArch64 register selected by the dispatcher code, while return values are prepared for the postamble.
- Uses `OFFSET_arm64_PC`/ARM64 guest PC offset from `libvex_guest_offsets.h` and `VG_(tt_fast)` fast-cache set layout.

## Control Flow
The preamble saves required registers and the original result-buffer pointer, sets host FP/SIMD control state to the expected default, records the guest-state pointer, and branches to the initial host translation. Continuation points set trace codes and optional patch locations before branching to `postamble`. The indirect continuation reads the guest PC, computes the translation-cache fast hash, probes four ways, promotes hits, and branches to cached host code; misses return `VG_TRC_INNER_FASTMISS`. The postamble checks FP/SIMD state, writes two result words, restores registers, and returns.

## Dependencies
- Includes `pub_core_basics_asm.h`, `pub_core_dispatch_asm.h`, `pub_core_transtab_asm.h`, and `libvex_guest_offsets.h`.
- Compiled under `VGP_arm64_freebsd`.
- Uses AArch64 assembler syntax and `MARK_STACK_NO_EXEC`.

## Integration Points
- Called by Valgrind's scheduler/dispatcher C code for FreeBSD arm64.
- Generated code and chaining stubs target the exported continuation labels.
- Fast-cache hash constants, `FastCacheSet` offsets, guest PC offsets, and TRC values must match shared headers.

## Risks
- AArch64 immediate/address materialization in continuation stubs must match generated-code patch calculations.
- Register conventions between generated code and dispatcher are platform-critical.
- FPCR/FPSR invariant handling must distinguish tolerated status flags from real control-state corruption.
- Any divergence from the Linux arm64 dispatcher should be intentional and ABI-driven.

## Test/Build Signals
- Build signal: successful `VGP_arm64_freebsd` assembly and linkage with continuation labels.
- Runtime tests should exercise normal entry, chain patch requests, indirect hits in all ways, miss exits, assisted exits, and event-counter exits.
- FreeBSD-specific smoke tests should confirm ABI save/restore and symbol export behavior.
