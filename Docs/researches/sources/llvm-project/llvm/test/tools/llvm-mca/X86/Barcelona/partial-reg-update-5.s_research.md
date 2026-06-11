# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Barcelona/partial-reg-update-5.s

Source group: `group-007087-99fbc73654ce`
Grouped report: `Docs/researches/groups/group-007087-99fbc73654ce_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Barcelona/partial-reg-update-5.s`
Single-instruction reproducer for the partial-register stall behavior of `lzcntw %ax,%bx` under iteration. Its integration role is to isolate raw latency/throughput plus the false dependency signature without interference from surrounding instructions.
