# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/xchg.s

Source group: `group-007103-25230170eb34`
Grouped report: `Docs/researches/groups/group-007103-25230170eb34_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/xchg.s`
- Purpose: validates BtVer2 modeling of memory `xchg`, which on x86 has implicit locked semantics for memory operands and should therefore behave like a high-latency serialized RMW.
- Important configuration: single timeline run with `-iterations=2`; sequence is `xchg %ecx, (%rsp)` followed by dependent integer ops to expose backpressure.
- Key symbols/data: `xchgl %ecx, (%rsp)` is expected as `3` uOps, latency `16`, throughput `16.00`; total block throughput is also `16.0`, showing it dominates the region.
- Dependencies/integration: same `llvm-mca`/`FileCheck` path as other test files, but this one implicitly cross-checks consistency with the locked `xadd` test.
- Risks/study notes: because the checks encode exact wait times and per-resource splits, small changes in memory-RMW lowering or BtVer2 resource mapping will fail the test; the difference from `xadd.s` is especially useful for studying how exchange and arithmetic-RMW are distinguished in the model.
