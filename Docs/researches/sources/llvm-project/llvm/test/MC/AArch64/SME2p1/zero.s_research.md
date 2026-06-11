# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2p1/zero.s

Source group: `group-006727-4a859cd6a273`
Grouped report: `Docs/researches/groups/group-006727-4a859cd6a273_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p1/zero.s`
- Purpose: positive encode/decode coverage for SME2.1 `zero za.d` forms.
- Key symbols/config: uses `CHECK-INST`, `CHECK-ENCODING`, `CHECK-ERROR`, `CHECK-UNKNOWN`; tests plain range forms (`0:1`, `0:3`, etc.) plus scalar-index and `vgx2`/`vgx4` forms; round-trips through `llvm-mc` and `llvm-objdump`.
- Dependencies: requires `+sme2p1`; absence must produce “instruction requires: sme2p1”.
- Risks/study notes: this file is effectively the visible contract for operand encodings and unknown-disassembly behavior when the feature bit is disabled.
