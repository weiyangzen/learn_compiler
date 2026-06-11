# Research: sources/llvm-project/llvm/test/MC/AArch64/armv8.1a-vhe.s

Source group: `group-006746-de7146fca297`
Grouped report: `Docs/researches/groups/group-006746-de7146fca297_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.1a-vhe.s`
- Purpose: encoding-only coverage for Virtualization Host Extensions system registers introduced around Armv8.1-A.
- Important symbols/configuration: single `llvm-mc -mattr=+v8.1a` run; tests many `msr` names like `TTBR1_EL2`, `SCTLR_EL12`, `CNTP_*_EL02`, `CNTV_*_EL02`.
- Dependencies: system-register name table and encoding map for VHE aliases/EL12 and EL02 forms.
- Integration role: catches wrong op0/op1/CRn/CRm/op2 mappings for system registers and alias spelling/casing changes in emitted assembly.
- Risks: only positive coverage; no negative gating in this file, so invalid-access diagnostics are tested elsewhere.
- Study notes: this file is useful as a compact register-encoding reference for EL12/EL02 VHE-specific sysregs.
