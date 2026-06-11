# Research: sources/llvm-project/llvm/test/MC/AArch64/SME/smops-32.s

Source group: `group-006713-61ce7368080c`
Grouped report: `Docs/researches/groups/group-006713-61ce7368080c_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME/smops-32.s`
- Purpose: positive tests for signed outer-product subtract/update `smops ... za?.s, z?.b, z?.b`.
- Important symbols/config: same operand structure as `smopa-32.s`, but with `smops` encoding.
- Dependencies/integration: standard encode/disassemble/feature-gate path for base SME.
- Risks/study notes: nearby encodings differ from `smopa` mainly in opcode subfields; the operand matrix is intentionally parallel for regression comparison.
