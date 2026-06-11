# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/abs.s

Source group: `group-006728-a7fd25e27aa4`
Grouped report: `Docs/researches/groups/group-006728-a7fd25e27aa4_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/abs.s`
Positive encoding/disassembly coverage for predicated `abs` across `.b/.h/.s/.d`, enabled by either `+sve` or `+sme`. The movprfx pairs at the end verify legal compatibility and preserve exact encodings, so the file serves both as opcode coverage and a canonicalization check for unary predicated arithmetic.
