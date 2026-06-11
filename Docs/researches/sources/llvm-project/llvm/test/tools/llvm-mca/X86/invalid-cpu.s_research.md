# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/invalid-cpu.s

Source group: `group-007183-a689a069dd49`
Grouped report: `Docs/researches/groups/group-007183-a689a069dd49_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/invalid-cpu.s`
Purpose: checks the diagnostic for an unknown `-mcpu=foo`. The important behavior is fallback with a message that the processor is not recognized, rather than a crash or silent acceptance. Integration role: target/cpu option parsing.
