# Research: sources/llvm-project/llvm/unittests/Target/AArch64/AArch64SVESchedPseudoTest.cpp

Source group: `group-007263-7a76afcf60eb`
Grouped report: `Docs/researches/groups/group-007263-7a76afcf60eb_research.md`

## `sources/llvm-project/llvm/unittests/Target/AArch64/AArch64SVESchedPseudoTest.cpp`
- Purpose and integration: verifies that SVE pseudo-instructions inherit scheduler latency from their mapped real instructions for a set of AArch64 CPUs.
- Important symbols and dependencies: target setup mirrors the register-info test; `isInstructionSupportedByCPU` uses generated `computeAvailableFeatures` and `computeRequiredFeatures`; `runSVEPseudoTestForCPU` iterates `AArch64::INSTRUCTION_LIST_END`, resolves `getSVEPseudoMap`, and compares maximum write latencies from `MCSchedClassDesc`.
- Risks and study notes: this is CPU-model- and scheduler-table-sensitive, and it intentionally skips instructions absent from the tested CPU’s scheduler model; adding new pseudos or changing feature gating/sched classes can break this without any functional codegen change.
