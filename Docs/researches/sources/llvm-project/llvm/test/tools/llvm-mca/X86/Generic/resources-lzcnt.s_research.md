# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Generic/resources-lzcnt.s

Source group: `group-007110-834068a88f86`
Grouped report: `Docs/researches/groups/group-007110-834068a88f86_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Generic/resources-lzcnt.s`
Purpose: tests `lzcnt` for 16/32/64-bit register and memory forms. Important modeled cost is `1 uOp / 3 cyc / 1.00 RT` for register operands and `2 uOps / 8 cyc` for memory operands, all concentrated on SBPort1 plus loads. Integration role: provides the complement to `popcnt`/`tzcnt` in the scalar bit-count family. Study note: useful for comparing `lzcnt` with `tzcnt` in this generic model, where both share the same latency/throughput profile.
