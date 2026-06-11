# Research: sources/llvm-project/llvm/test/MC/Hexagon/align-leb128.s

Source group: `group-006914-abe8b983eb1b`
Grouped report: `Docs/researches/groups/group-006914-abe8b983eb1b_research.md`

## `sources/llvm-project/llvm/test/MC/Hexagon/align-leb128.s`
Purpose: shows that late packet alignment must not break LEB128 relocations derived from label differences. It combines `.align`, `.size`, `.word`, and `.uleb128`; risk is section-final padding invalidating earlier variable-length encodings.
