# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Haswell/resources-lea.s

Source group: `group-007114-c26b1298abf6`
Grouped report: `Docs/researches/groups/group-007114-c26b1298abf6_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Haswell/resources-lea.s`
Purpose: exhaustive address-generation test for `lea` over many base/index/scale/displacement combinations and destination widths. Important symbols are the hundreds of addressing patterns and the checks asserting that every sampled form is a single-uOp, latency-1, `0.50` throughput instruction. Dependencies are the assembler parser, `llvm-mca`, FileCheck, and Haswell port model. Integration role: ensures address-generation complexity in these sampled forms does not accidentally regress into slower LEA scheduling entries. Risks: the file is enormous and repetitive, so meaningful corner cases can be lost in noise, and it only covers scales up to `2` in the prompt. Study notes: all tested forms map evenly to ports 1 and 5, reinforcing that Haswell treats these LEAs uniformly in this model.
