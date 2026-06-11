# Research: sources/llvm-project/llvm/test/MC/AArch64/SME/smops-64.s

Source group: `group-006713-61ce7368080c`
Grouped report: `Docs/researches/groups/group-006713-61ce7368080c_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME/smops-64.s`
- Purpose: positive tests for 64-bit `smops` on `za?.d` with halfword inputs.
- Important symbols/config: uses `+sme-i16i64`; otherwise mirrors the `smopa-64` test structure.
- Dependencies/integration: verifies the i16i64 extension path for the subtract/update variant.
- Risks/study notes: paired with `smopa-64.s`, this file helps isolate opcode differences from matcher differences.
