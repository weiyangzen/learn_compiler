# Research: sources/llvm-project/llvm/test/MC/RISCV/xqcics-valid.s

Source group: `group-006942-03e669afd1d6`
Grouped report: `Docs/researches/groups/group-006942-03e669afd1d6_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/xqcics-valid.s`
Positive test for `Xqcics` encodings across signed-immediate boundary values and all select variants. It verifies assembly/disassembly/encoding round-trip without alias complexity, making it a clean opcode map for this extension. Integration role is basic MC backend correctness for the conditional-select family. Risk: no negative overlap or relocation cases are covered here; study note: repeated `-16`, `15`, and mixed-immediate placements make this file a good quick reference for operand ordering.
