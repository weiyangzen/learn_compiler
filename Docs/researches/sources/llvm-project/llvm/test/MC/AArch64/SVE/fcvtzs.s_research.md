# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/fcvtzs.s

Source group: `group-006730-28ecb008d421`
Grouped report: `Docs/researches/groups/group-006730-28ecb008d421_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fcvtzs.s`
- Positive encoding/disassembly test for `fcvtzs` across legal `.h/.s/.d` destination/source combinations.
- Uses the standard LLVM MC pipeline: assemble with/without features, round-trip through `llvm-objdump`, and check unknown decode when SVE is disabled.
- `movprfx` compatibility is explicitly covered. Risk area: conversions are easy to regress because legal width combinations differ from plain `fcvt`.
