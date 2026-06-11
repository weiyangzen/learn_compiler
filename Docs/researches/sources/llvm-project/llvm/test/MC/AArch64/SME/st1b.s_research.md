# Research: sources/llvm-project/llvm/test/MC/AArch64/SME/st1b.s

Source group: `group-006713-61ce7368080c`
Grouped report: `Docs/researches/groups/group-006713-61ce7368080c_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME/st1b.s`
- Purpose: positive tests for byte tile stores, horizontal and vertical.
- Important symbols/config: covers brace/no-brace aliases, plain predicate form (`pN`), `[xN, xM]` and `[sp]`.
- Dependencies/integration: standard SME MC pipeline with encode/decode and unknown-disassembly checks.
- Risks/study notes: store syntax differs from load syntax only in predicate qualifier and opcode bits, so this file is useful for comparing load/store matcher behavior side by side.
