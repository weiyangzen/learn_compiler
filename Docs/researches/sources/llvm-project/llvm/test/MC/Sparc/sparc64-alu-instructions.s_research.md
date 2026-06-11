# Research: sources/llvm-project/llvm/test/MC/Sparc/sparc64-alu-instructions.s

Source group: `group-006943-74769fb4e9bb`
Grouped report: `Docs/researches/groups/group-006943-74769fb4e9bb_research.md`

## `sources/llvm-project/llvm/test/MC/Sparc/sparc64-alu-instructions.s`
Purpose: verify 64-bit V9 integer ops are available both on a 32-bit triple with `-mcpu=v9` and on a native 64-bit triple. Covered symbols are `sllx/srlx/srax/mulx/sdivx/udivx`; integration role is CPU-vs-triple feature exposure policy.
