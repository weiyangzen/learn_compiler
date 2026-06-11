# Research: sources/llvm-project/llvm/unittests/ExecutionEngine/MCJIT/MCJITCAPITest.cpp

Source group: `group-007241-7c11835fea5d`
Grouped report: `Docs/researches/groups/group-007241-7c11835fea5d_research.md`

## `sources/llvm-project/llvm/unittests/ExecutionEngine/MCJIT/MCJITCAPITest.cpp`
- **Purpose:** Exercises MCJIT through the C API, including custom memory managers, pass pipelines, stackmaps, reserve-allocation callbacks, yield callbacks, and global mappings.
- **Important symbols/configuration:** Global flags track callback execution; round-trip memory-manager callbacks forward to `SectionMemoryManager`; `TestReserveAllocationSpaceMemoryManager` records reserved vs used section sizes; fixture builds small IR modules/functions through the C API; `buildAndRunPasses` and `buildAndRunOptPasses` use `LLVMRunPasses`.
- **Dependencies:** LLVM C APIs for core/analysis/execution engine/targets/passes, `SectionMemoryManager`, host-triple gating via inherited `MCJITTestAPICommon`, and GoogleTest.
- **Integration role:** Defines how the public C API should behave for common MCJIT workflows and callback contracts.
- **Risks:** Heavy platform gating via `SKIP_UNSUPPORTED_PLATFORM` and additional architecture checks. Uses manual C API resource management extensively. Some tests encode Darwin/x86_64-specific unwind expectations.
- **Study notes:** Best file for understanding MCJIT’s C API contract surface and memory-manager callback ABI.
