# Research: sources/llvm-project/llvm/test/MC/PowerPC/ppc64-initial-cfa.s

Source group: `group-006933-e0d7bb5091e2`
Grouped report: `Docs/researches/groups/group-006933-e0d7bb5091e2_research.md`

## `sources/llvm-project/llvm/test/MC/PowerPC/ppc64-initial-cfa.s`
Purpose: verifies `.cfi_startproc` on PPC64 emits the expected minimal `.eh_frame` CIE/FDE and `.rela.eh_frame` relocation for both endian variants. Important configuration is the Linux GNU triple and the expected raw section bytes, showing no special divergence between “STATIC” and “PIC” checks here beyond naming. Integration role: guards unwinder metadata generation in the MC layer, not codegen proper. Risk/study note: because the file compares raw `.eh_frame` payload bytes, any CFI encoding change, even benign, will require synchronized updates.
