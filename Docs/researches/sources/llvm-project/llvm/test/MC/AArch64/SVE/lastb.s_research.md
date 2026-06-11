# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/lastb.s

Source group: `group-006731-aa2e3efe2fb2`
Grouped report: `Docs/researches/groups/group-006731-aa2e3efe2fb2_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/lastb.s`
Purpose: positive encode/decode coverage for `lastb` into GPR and SIMD-scalar destinations. Important symbols: `.b/.h/.s/.d` vector source widths and exact encoding bytes distinct from `lasta`. Integration role: regression guard for the second active-element extraction opcode. Risks/study notes: this is best read alongside `lasta.s` to isolate opcode-bit changes.
