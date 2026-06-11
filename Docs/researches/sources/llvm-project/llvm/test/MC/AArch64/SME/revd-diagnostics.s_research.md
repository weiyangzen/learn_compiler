# Research: sources/llvm-project/llvm/test/MC/AArch64/SME/revd-diagnostics.s

Source group: `group-006713-61ce7368080c`
Grouped report: `Docs/researches/groups/group-006713-61ce7368080c_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME/revd-diagnostics.s`
- Purpose: negative tests for `revd`.
- Important symbols/config: restricted predicate must be `p0-p7/m`, element width must remain `.q`, and the instruction is marked incompatible after `movprfx`.
- Dependencies/integration: tests both operand validation and assembler hazard diagnostics.
- Risks/study notes: one diagnostic mentions `sme2p2 or sve2p2` for `/z`, showing parser path overlap and potential wording sensitivity.
