# Research: sources/llvm-project/llvm/test/MC/AArch64/FP8_SME2/movt.s

Source group: `group-006712-011eff3faa1b`
Grouped report: `Docs/researches/groups/group-006712-011eff3faa1b_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/FP8_SME2/movt.s`
Positive MC test for SME LUT v2 `movt`, covering plain `movt zt0, zN` and indexed `zt0[idx, mul vl]` forms. Key config is `-mattr=+sme-lutv2` for assembly and `+sme2,+sme2p1,+sme-lutv2` for round-trip disassembly, showing this instruction sits at the intersection of LUT and newer SME feature plumbing. Integration role is to verify encoding bytes plus unknown-disassembly behavior when the feature is removed; risk is subtle feature implication changes.
