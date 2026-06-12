# Research: sources/valgrind/coregrind/m_dispatch/dispatch-ppc64le-linux.S

## Purpose

This file implements the PowerPC 64-bit little-endian Linux dispatch loop. It is structurally close to the big-endian PPC64 dispatcher but explicitly handles ELFv2 local entry setup with `_CALL_ELF == 2`, while retaining fallback descriptor code for other ABI forms.

## Important APIs/Data Structures

- `VG_(disp_run_translations)(UWord* two_words, void* guest_state, Addr host_addr)` is the main exported entry; in ELFv2 it is a direct function label with `.localentry`.
- `r3`, `r4`, and `r5` carry `two_words`, `guest_state`, and `host_addr`; `r31` carries the guest-state pointer inside generated code.
- `r6/r7` carry dispatch result words until the postamble stores them.
- TOC entries reference `vgPlain_tt_fast`, xindir stats, and `vgPlain_machine_ppc64_has_VMX`.
- Continuation labels are emitted with ELFv2 direct labels or OPD descriptors depending on `_CALL_ELF`.

## Control Flow

For ELFv2, the entry computes `r2` from the TOC-relative local-entry sequence before executing the shared dispatch body. The body saves LR, CR, nonvolatile GPRs and FPRs, saves VMX state when available, resets FPSCR and VSCR, creates a generated-code frame, sets `r31 = guest_state`, and branches to the translated host address through CTR.

The postamble restores the generated-code frame, reinitializes FPSCR, validates VSCR[NJ], restores VMX/FPR/GPR state, writes `r6/r7` into `two_words`, restores CR and LR, and returns. Chain continuations set slow/fast chain TRCs and compute the patch site from LR minus the 28-byte generated call template. `xindir` performs a four-way `VG_(tt_fast)` lookup for `OFFSET_ppc64_CIA(r31)`, including way promotion and stats updates.

## Dependencies

- `pub_core_basics_asm.h`, `pub_core_dispatch_asm.h`, and `pub_core_transtab_asm.h`.
- `libvex_guest_offsets.h` for the PPC64 current-instruction-address offset.
- `_CALL_ELF` controls ELFv2 versus descriptor-style symbol emission.
- Runtime VMX availability is read from `VG_(machine_ppc64_has_VMX)`.
- Compilation is gated by `VGP_ppc64le_linux`.

## Integration Points

The file is the ABI boundary between coregrind C and PPC64LE generated code. Generated translations must use `r31` as the guest-state base and call the exported continuation labels with the expected LR state. Linkage integration depends on correct TOC setup in direct ELFv2 local entries, especially because the continuation labels also load the TOC before using TOC-resolved globals.

## Risks

The file has both ELFv2 and non-ELFv2 emission paths, so assembler/linker combinations can expose symbol-size or descriptor mistakes. Patch-site arithmetic depends on the generated sequence size. The hand-written fast-cache probe must stay synchronized with the `FastCacheSet` layout. VMX restore behavior and VRSAVE handling should be tested on VMX-capable hosts.

## Test/Build Signals

Build signals include successful PPC64LE assembly with `_CALL_ELF == 2`, valid `.localentry` directives, and no TOC relocation failures. Runtime signals include translated-code entry, correct slow/fast chain patching, valid indirect-branch hit/miss stats, and no invariant failures when generated code respects FPSCR/VSCR expectations.
