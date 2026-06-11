# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/resources-prefetchw.s

Source group: `group-007101-ac6aca6d756c`
Grouped report: `Docs/researches/groups/group-007101-ac6aca6d756c_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/resources-prefetchw.s`
- Purpose: covers prefetch hint instructions `prefetch` and `prefetchw`.
- Important configuration/symbols: both are modeled as 1 uOp, latency 3, throughput 1.00, and marked as both `MayLoad` and `MayStore`.
- Dependencies/integration: only `JLAGU` is consumed in resource pressure, so the test mainly asserts address-generation treatment rather than arithmetic execution.
- Risks/study notes: prefetch instructions are semantically advisory, so schedule models often drift. The `MayStore` marking is notable and should be preserved only if intended by the backend model.
