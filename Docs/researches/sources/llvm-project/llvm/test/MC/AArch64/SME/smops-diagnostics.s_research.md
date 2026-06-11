# Research: sources/llvm-project/llvm/test/MC/AArch64/SME/smops-diagnostics.s

Source group: `group-006713-61ce7368080c`
Grouped report: `Docs/researches/groups/group-006713-61ce7368080c_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME/smops-diagnostics.s`
- Purpose: negative tests for `smops`.
- Important symbols/config: same validation axes as `smopa-diagnostics.s`: tile range, restricted predicates, `/m` qualifier, and source width compatibility.
- Dependencies/integration: assembler diagnostics under both SME feature bits.
- Risks/study notes: parallel structure with `smopa-diagnostics.s` suggests both instructions share matcher logic with opcode-specific dispatch.
