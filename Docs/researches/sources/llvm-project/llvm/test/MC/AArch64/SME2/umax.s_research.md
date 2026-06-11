# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/umax.s

Source group: `group-006723-cd9b4ba0cad6`
Grouped report: `Docs/researches/groups/group-006723-cd9b4ba0cad6_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/umax.s`
- Purpose: positive encoding/disassembly matrix for unsigned maximum on grouped vectors.
- Important symbols/config: standard SME2 MC harness; unknown-opcode checks confirm SME2 gating.
- Visible instruction space: `.h`, `.s`, `.d`, and `.b` element widths; 2-register and 4-register destination/source lists; third operand as either a single restricted vector or a matching grouped vector list.
- Dependencies/integration: validates encoder/decoder behavior and canonical printer formatting for grouped vector-list arithmetic without ZA operands.
- Risks: highly repetitive and tightly coupled to pretty-print spacing; only positive cases are present.
- Study notes: compare with `umin.s` to isolate the opcode-bit differences between unsigned max and min while holding operand structure constant.
