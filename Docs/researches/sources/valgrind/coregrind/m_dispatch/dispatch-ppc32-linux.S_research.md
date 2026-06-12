# Research: sources/valgrind/coregrind/m_dispatch/dispatch-ppc32-linux.S

## Purpose

This file implements Valgrind's 32-bit PowerPC Linux dispatch loop. It saves the SysV host state, prepares FP and AltiVec state for VEX-generated code, jumps to a translated block, and handles the architecture-specific continuation labels used when translated code must return to coregrind.

## Important APIs/Data Structures

- `VG_(disp_run_translations)(UWord* two_words, void* guest_state, Addr host_addr)` is the exported pseudo-function. It uses `r3` for `two_words`, `r4` for `guest_state`, and `r5` for the host target.
- The generated-code guest-state pointer is `r31`.
- Return values are staged in `r6` and `r7` before being stored into `two_words`.
- Continuation symbols are `VG_(disp_cp_chain_me_to_slowEP)`, `VG_(disp_cp_chain_me_to_fastEP)`, `VG_(disp_cp_xindir)`, `VG_(disp_cp_xassisted)`, and `VG_(disp_cp_evcheck_fail)`.
- The indirect-branch fast cache uses `VG_(tt_fast)` entries addressed through `FCS_g*` and `FCS_h*`, with stats counters for xindirs, hits by way, and misses.

## Control Flow

The entry saves LR, creates a 496-byte aligned frame, conditionally saves floating-point registers when `VG_(machine_ppc32_has_FP)` is true, saves GPRs, conditionally saves AltiVec state when `VG_(machine_ppc32_has_VMX)` and `HAS_ALTIVEC` apply, saves CR, resets FPSCR and VSCR to the generated-code defaults, creates a small outgoing frame, sets `r31 = guest_state`, and branches through CTR to `host_addr`.

The postamble resets FPSCR, checks VSCR's non-Java bit when AltiVec is present, converts violations to `VG_TRC_INVARIANT_FAILED`, restores saved registers, writes `r6/r7` to `two_words`, restores LR/SP, and returns. Chain continuations use LR to compute the patch site by subtracting the known generated call sequence size. The indirect continuation reads `OFFSET_ppc32_CIA(r31)`, hashes the guest address, probes four fast-cache ways with move-to-front-on-hit behavior for ways 1 through 3, and returns `VG_TRC_INNER_FASTMISS` on miss.

## Dependencies

- `pub_core_basics_asm.h` for common assembly macros and stack marking.
- `pub_core_dispatch_asm.h` for `VG_TRC_*`.
- `pub_core_transtab_asm.h` for `VG_TT_FAST_*` and `FCS_*` offsets.
- `libvex_guest_offsets.h` for `OFFSET_ppc32_CIA`.
- Runtime feature globals `VG_(machine_ppc32_has_FP)` and `VG_(machine_ppc32_has_VMX)`.
- Compilation is gated by `VGP_ppc32_linux`.

## Integration Points

The file is tightly coupled to the PPC32 code generator's register allocation and chain-call templates. Generated code must treat `r31` as the guest-state pointer, use the continuation labels for exits, and maintain the expected FP/AltiVec invariants. The translation-table offsets must match `pub_core_transtab_asm.h`, and callers must interpret `two_words` using the dispatch TRC protocol.

## Risks

The chain-me patch address assumes a 16-byte generated sequence. FP/VMX save and restore paths depend on feature globals matching actual CPU availability. A suspicious point is the VRSAVE restore block: it loads the saved word and then uses `mfspr` rather than `mtspr`, so research consumers should verify whether this is intentional or a latent restore typo. The hand-coded cache lookup must stay aligned with the C fast-cache layout.

## Test/Build Signals

Build signals include successful assembly on PPC32 Linux, with optional `HAS_ALTIVEC` paths compiling when enabled. Runtime signals include no invariant failures under normal translated execution, correct chain patching, expected increments of `VG_(stats__n_xIndirs_32)` and hit/miss counters, and stable behavior on machines both with and without FP/VMX support.
