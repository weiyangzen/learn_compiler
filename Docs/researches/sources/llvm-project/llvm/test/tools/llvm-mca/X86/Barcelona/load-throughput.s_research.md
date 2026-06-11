# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Barcelona/load-throughput.s

Source group: `group-007087-99fbc73654ce`
Grouped report: `Docs/researches/groups/group-007087-99fbc73654ce_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Barcelona/load-throughput.s`
Load-only counterpart to the previous file, isolating memory-read throughput across scalar, MMX, and XMM widths. Important checks are the consistent ~2 loads/cycle behavior, `SBPort23` splitting, and the higher 6-cycle latency for `movaps`; study note: use this to separate pure load capacity from store-address/store-data effects.
