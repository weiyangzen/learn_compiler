# Research: sources/llvm-project/llvm/test/MC/Lanai/conditional_inst.s

Source group: `group-006915-5e8ca2aa694d`
Grouped report: `Docs/researches/groups/group-006915-5e8ca2aa694d_research.md`

## `sources/llvm-project/llvm/test/MC/Lanai/conditional_inst.s`
Lanai MC test for conditional branches, conditional ALU ops, SCC, and fixups. Important structure is `-show-encoding -show-inst`, exposing MCInst names like `BRCC`, `JR`, `SCC`, `ADD_R`, plus relocation kind `FIXUP_LANAI_25`; it integrates as both encoding and instruction-selection surface coverage. Risk is heavy dependence on exact MCInst dumps; study branch classes, SCC, then conditional ALU.
