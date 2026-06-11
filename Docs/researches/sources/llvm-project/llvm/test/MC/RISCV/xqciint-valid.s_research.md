# Research: sources/llvm-project/llvm/test/MC/RISCV/xqciint-valid.s

Source group: `group-006942-03e669afd1d6`
Grouped report: `Docs/researches/groups/group-006942-03e669afd1d6_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/xqciint-valid.s`
Positive encoding/disassembly test for `xqciint` custom interrupt instructions. It exercises edge values for `setinti`/`clrinti`, compressed register forms (`clrint`, `setint`, `dir`, `eir`) and zero-operand control flow (`mienter`, `mileaveret`, `mret`, `mnret`). Integration role is end-to-end MC coverage for the extension’s instruction set. Risk: no relocation or alias interplay beyond compressed disassembly. Study note: the immediate forms use standard 32-bit encodings while many control/hint forms are 16-bit.
