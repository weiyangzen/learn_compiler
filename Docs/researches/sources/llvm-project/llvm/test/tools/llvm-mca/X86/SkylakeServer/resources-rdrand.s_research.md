# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/SkylakeServer/resources-rdrand.s

Source group: `group-007153-b6be957b35f4`
Grouped report: `Docs/researches/groups/group-007153-b6be957b35f4_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/SkylakeServer/resources-rdrand.s`
- Purpose: tests hardware RNG instruction `rdrand` in 16/32/64-bit forms.
- Important symbols/config: all forms are modeled as 1 uOp, latency 100, throughput 0.25, with side effects but no memory flags.
- Dependencies/integration: covers special instruction metadata and scheduler handling for long-latency nondeterministic instructions.
- Risks/study notes: this is a coarse model, not a microarchitectural benchmark. It mainly guards that `llvm-mca` continues to classify `rdrand` as expensive and side-effecting.
