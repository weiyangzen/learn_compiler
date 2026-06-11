# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/AlderlakeP/resources-lea.s

Source group: `group-007083-1b8dd57a3672`
Grouped report: `Docs/researches/groups/group-007083-1b8dd57a3672_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/AlderlakeP/resources-lea.s`
- Purpose/integration: exhaustive addressing-mode sweep for `lea` over 16/32/64-bit destinations, multiple base/index/scale/displacement combinations, and three displacement classes (`0`, `-16`, `1024`); 32/64-bit forms are always 1 uOp / 1-cycle / 1.00 throughput, while 16-bit `leaw` is consistently modeled as 2 uOps / 2-cycle and consumes extra ports.
- Risks/study notes: this file is mainly about proving addressing complexity does not alter Alder Lake’s `lea` table entries in this subset, while operand size does; duplicated shapes like explicit scale `1` vs omitted scale help catch printer normalization and instruction-selection aliasing issues.
