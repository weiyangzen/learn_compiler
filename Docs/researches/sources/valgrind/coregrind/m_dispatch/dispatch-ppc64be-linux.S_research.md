# Research: sources/valgrind/coregrind/m_dispatch/dispatch-ppc64be-linux.S

## Purpose

This file implements the PowerPC 64-bit big-endian Linux dispatch loop for Valgrind. It follows the PPC64 ELFv1 style with function descriptors in `.opd`, preserves host state, prepares generated-code FP/VMX state, and provides continuation labels for chain exits, indirect-branch resolution, assisted exits, and event-counter failures.

## Important APIs/Data Structures

- `VG_(disp_run_translations)` is exposed as an OPD descriptor whose code label is `.VG_(disp_run_translations)`.
- Arguments follow PPC64 ABI registers: `r3` is `two_words`, `r4` is `guest_state`, and `r5` is `host_addr`.
- The generated-code guest-state pointer is `r31`; dispatch return words use `r6` and `r7`.
- TOC entries reference `vgPlain_tt_fast`, indirect-branch stats counters, and `vgPlain_machine_ppc64_has_VMX`.
- Continuation labels are also exported through OPD descriptors and dot-code labels.

## Control Flow

Entry saves LR and CR in the caller frame, creates a 624-byte frame, saves nonvolatile GPRs, FPRs, `two_words`, and VMX state when present. It resets FPSCR with a reliable zero value, clears VSCR[NJ] when VMX exists, creates a 48-byte frame for generated code, stores `guest_state` in `r31`, and branches through CTR to `host_addr`.

The postamble removes the generated-code frame, resets FPSCR, checks VSCR[NJ], converts failures to `VG_TRC_INVARIANT_FAILED`, restores VMX/FPR/GPR state, writes `r6` and `r7` to `two_words`, restores CR/LR/SP, and returns. Chain continuations compute patch sites from LR minus the fixed 28-byte call template. `xindir` reads `OFFSET_ppc64_CIA(r31)`, hashes the guest address after shifting by two, probes the four-way fast cache, moves hit entries upward, and returns `VG_TRC_INNER_FASTMISS` on miss.

## Dependencies

- `pub_core_basics_asm.h`, `pub_core_dispatch_asm.h`, and `pub_core_transtab_asm.h`.
- `libvex_guest_offsets.h` for `OFFSET_ppc64_CIA`.
- PPC64 TOC and OPD conventions for symbol linkage.
- Runtime VMX feature global `VG_(machine_ppc64_has_VMX)`.
- Compilation is gated by `VGP_ppc64be_linux`.

## Integration Points

This dispatch loop integrates with PPC64BE generated translations through the `r31` guest-state contract and the continuation symbol ABI. It also integrates with the translation cache via TOC-resolved `VG_(tt_fast)` and with the core dispatcher through the `two_words` TRC result protocol. The OPD descriptors are essential integration points for linkers and callers using ELFv1 function descriptors.

## Risks

ELFv1 descriptor handling makes symbol naming more delicate than plain labels. The chain patch offset is tied to the generated `imm64-fixed5/mtctr/btctr` sequence. VMX save/restore and VSCR checks must preserve live return registers `r6/r7`. Like the PPC32 file, the VRSAVE restore block uses `mfspr` after loading the saved word, which should be checked against intended restore semantics.

## Test/Build Signals

Relevant build signals are successful PPC64BE assembly and correct `.opd`/TOC relocation handling. Runtime signals include entering code-cache translations, returning valid TRCs, correct indirect-branch hit/miss counters, no normal-path `VG_TRC_INVARIANT_FAILED`, and correct behavior when VMX support is disabled or enabled.
