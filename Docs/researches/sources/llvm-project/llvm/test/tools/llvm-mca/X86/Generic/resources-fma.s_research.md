# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Generic/resources-fma.s

Source group: `group-007110-834068a88f86`
Grouped report: `Docs/researches/groups/group-007110-834068a88f86_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Generic/resources-fma.s`
Purpose: massive table-driven scheduler test for FMA3 forms across add/sub, negated variants, scalar vs packed, and 132/213/231 operand orderings. The important visible result is uniformity: every register form here is modeled as `1 uOp / 5 cyc / 0.50 RT`, every memory-source form as `2 uOps / 10 cyc / 0.50 RT`, with all pressure split evenly across SBPort0 and SBPort1 and loads on SBPort23. Integration role: this is the baseline generic X86 FMA3 resource contract used to detect any accidental per-opcode divergence. Risk/study note: because every variant is expected to match, the file is excellent for finding unintended table omissions but poor for studying semantic differences among encodings.
