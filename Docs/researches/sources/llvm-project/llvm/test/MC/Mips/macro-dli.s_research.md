# Research: sources/llvm-project/llvm/test/MC/Mips/macro-dli.s

Source group: `group-006921-9368bda890ca`
Grouped report: `Docs/researches/groups/group-006921-9368bda890ca_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/macro-dli.s`
- Purpose/config/deps/integration: Pure 64-bit immediate loader test for `dli`, covering the same value-space partitions as `macro-dla.s` but without base registers or relocations. It validates instruction selection among `addiu`, `ori`, `lui`, `dsll`, `dsll32`, and `dsrl32` on `mips64r2` and `mips64r6`.
- Risks/study notes: The matrix is mechanically repetitive but very valuable as an oracle for constant-materialization rules. It is the cleanest study file for LLVM’s 64-bit immediate synthesis without addressing complications.
