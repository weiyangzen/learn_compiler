# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/show-encoding.s

Source group: `group-007183-a689a069dd49`
Grouped report: `Docs/researches/groups/group-007183-a689a069dd49_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/show-encoding.s`
Purpose: verifies `-show-encoding` extends Instruction Info with encoding size and raw opcode bytes. The mixed scalar/AVX/load/store/branch block ensures MCA prints normalized disassembly, existing performance metrics, and exact encodings side by side. Risk: tightly bound to MC encoding/printer output formatting.
