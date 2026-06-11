# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/stack-engine-pop.s

Source group: `group-007184-94f788b37b34`
Grouped report: `Docs/researches/groups/group-007184-94f788b37b34_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/stack-engine-pop.s`
Purpose: tests Skylake stack-engine handling for consecutive `popq` instructions under `llvm-mca`. Important symbols/configuration: two iterations, summary/resource/timeline checks, expected `popq` cost of 2 uOps and latency 6, and explicit port-pressure assertions on load/AGU/ALU ports. Dependencies/integration: exercises the X86 scheduling model’s special stack-pointer update behavior rather than plain load modeling. Risks/study notes: exact cycle/uOp counts are tightly coupled to Skylake’s modeled stack engine and dispatch behavior, so backend scheduling tweaks will invalidate many lines.
