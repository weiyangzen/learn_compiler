# Research: sources/llvm-project/llvm/lib/Target/RISCV/RISCVInstrInfoXSf.td

Source group: `group-006570-a0bfe4ba4455`
Grouped report: `Docs/researches/groups/group-006570-a0bfe4ba4455_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVInstrInfoXSf.td`
- Purpose: very broad SiFive vendor-extension file covering VCIX/VCIF vector custom instructions, vector MACCs, vector exp/approx-exp, narrowing clip, and a few system/cache-like instructions (`sf.cdiscard.d.l1`, `sf.cflush.d.l1`, `sf.cease`).
- Important symbols/config: the VCIX framework is the core abstraction (`VCIXType`, `VCIXRs1Info`, `VCIXInfo`, `RVInstVCCustom2Base`, `CustomSiFiveVCIX*`), with payload operands (`payload1/2/5`) and `tsimm5`; large pseudo/pattern families (`VPseudoVC_*`, `sf_vc_*_se`, `VPatVC_*`) connect intrinsics and SDNodes to emitted instructions.
- Dependencies: heavily depends on LLVM RVV metaprogramming (`MxList*`, `FPList*`, `VPat*`, `VPseudo*`, `AltFmtType`, `SF_VCIX_STATE`, scheduling helpers) and many fine-grained feature predicates (`HasVendorXSfvcp`, `HasVendorXSfvqmaccdod`, `HasVendorXSfvfexpAnyFloat`, etc.).
- Integration role: this is both ISA definition and a sizable codegen bridge; it encodes instruction families, special constraints, alternative-format handling, implicit VCIX state tracking, and intrinsic lowering for both integer and floating vector forms.
- Risks/study notes: this file is easy to misread because generated record names are assembled from many dimensions; some concrete XSfvcp instructions are marked side-effecting while many pseudos are modeled as pure, so post-isel/state plumbing matters; widening, early-clobber, `ReadsPastVL`, and alt-format gating are the main invariants to track.
