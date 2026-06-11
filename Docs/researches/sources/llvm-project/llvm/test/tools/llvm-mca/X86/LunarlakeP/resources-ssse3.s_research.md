# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/LunarlakeP/resources-ssse3.s

Source group: `group-007128-a8d043076658`
Grouped report: `Docs/researches/groups/group-007128-a8d043076658_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/LunarlakeP/resources-ssse3.s`
- Purpose: covers SSSE3 absolute value, align, horizontal add/sub, multiply-add, shuffle, and sign instructions for both MMX and XMM forms.
- Important config/symbols: each family is paired across `%mm` and `%xmm` operands plus memory forms, making it easy to compare MMX vs XMM scheduling.
- Dependencies: standard Lunarlake `llvm-mca` flow.
- Integration role: regression suite for SSSE3’s packed-integer data-rearrangement instructions, where MMX and XMM forms have visibly different costs.
- Risks: dual MMX/XMM coverage enlarges maintenance cost; backend rebalancing between legacy MMX and XMM execution domains will touch many lines.
- Study notes: XMM forms are often cheaper in uOps than MMX for the same instruction family; horizontal ops use vector ports 02/03 heavily, while plain sign/abs ops are much lighter.
